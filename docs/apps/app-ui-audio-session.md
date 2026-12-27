---
title: "App UI Audio Session: Realtime Voice"
description: "Open a full-duplex voice session from your bundle — streaming ASR, your App's agent (or no LLM), streaming TTS with barge-in, live context injection and TTS-only say() — relayed by the host so the iframe never holds a token."
section: apps
slug: app-ui-audio-session
order: 17
updated: 2026-12-27
estimated_minutes: 10
category: "App UI"
---

`anna.audio.session()` gives an App the **same realtime voice pipeline as the
main-chat voice mode**: the user talks, the host runs streaming speech
recognition, feeds each finished sentence to an LLM, and streams synthesized
speech back while the user can barge in. Two things are specific to Apps:

- **`setContext(text)`** — inject your App's *live state* (a game digest, the
  current document, sensor readings) into the next turn's prompt. It is
  replaced, not appended, and never enters the conversation history.
- **`say(text)`** — speak any text through the same streaming TTS **without** an
  LLM round-trip (alerts, countdowns, canned phrases), with priority and
  pre-emption.

The LLM behind the session is **your App's agent session** (`llm: "agent"`,
same tool surface as [`anna.agent.session`](/developers/apps/llm-and-agent)),
one of the user's **durable conversations** (`llm: "conversation"` — see
[Talking to a durable conversation](#talking-to-a-durable-conversation)), or
nothing at all (`llm: "none"` — ASR events + `say()` only).

> **Choose the right audio surface.** `audio.speak` / `audio.transcribe`
> ([App UI Media](/developers/apps/app-ui-media)) are one-shot and synchronous;
> the session is a long-lived, streaming, billed-while-you-send connection.
>
> | Need | Use |
> |---|---|
> | Read a sentence aloud, no conversation | `audio.speak` (sync, URL or inline) |
> | Transcribe a recording the user already made | `audio.transcribe` (sync; length cap per model, 5 min on the default) |
> | Live conversation, partial transcripts, barge-in | **`audio.session`** |
> | Low-latency spoken alerts while the user does something else | **`audio.session`** with `llm: "none"` + `say()` |
> | Push-to-talk question answered by *your* agent with *your* live context | **`audio.session`** with `llm: "agent"` + `setContext()` |
> | Live captions for several audio tracks (microphone + a shared tab) | **`audio.session`** with `llm: "none"`, [one per track](#multiple-live-transcripts-in-one-window) |
> | A voice call inside a chat thread the user comes back to | **`audio.session`** with `llm: "conversation"` + `conversation_uuid` |

## How it reaches the host

`audio.session.*` is **not** a dispatcher RPC. The iframe posts
`audio.session.{open, send, flush, context, say, interrupt, close}` to the host
page; the **host bridge** (`anna-app-host-bridge.js` on the dashboard, the
anna-mobile shell on phones) handles them locally — it opens
`wss://{host}/api/v1/anna-apps/runtime/voice?window_uuid=…` with the user's
cookie, relays audio and control messages up, and forwards every server event
down as a single `audio.session` bridge event that the SDK routes to your
`VoiceSession` handle.

```
iframe ──postMessage──► host bridge ──WebSocket──► nexus VoiceGateway
  mic PCM16 ───────────► audio_data ─────────────► streaming ASR ─┐
  setContext ──────────► set_context                              ▼
  say ─────────────────► say                     LLM (your agent session | none)
  ◄── asr_* / llm_* / tts_audio / say_* / interrupted ◄── streaming TTS
```

Consequences you can rely on:

- The iframe never sees a token, cookie or socket — the sandbox invariants of
  [App UI Overview](/developers/apps/app-ui-overview) hold unchanged.
- A window can hold several sessions at once. Each has its own connection,
  events and billing; one that fails, drops or ends never affects the others —
  see [Multiple live transcripts in one window](#multiple-live-transcripts-in-one-window).
- Closing the window or reloading the iframe ends its sessions automatically.
- Hosts without the relay (older dashboards, SDK < 0.21.0) answer
  `unknown_method` / `not_supported` — feature-detect with
  `typeof anna.audio?.session === "function"` and fall back to `audio.speak`.

## What you declare

The voice session, like every Host API surface, is available to any
installed, enabled App — there is no `host_api` entry and no user toggle for
it. The one thing you must declare is the **browser** microphone permission,
because the sandboxed iframe cannot call `getUserMedia` without it:

```json
"ui": {
  "browser_permissions": ["microphone"]
}
```

The host then renders your iframe with `allow="microphone 'src'"` and serves
the bundle with `Permissions-Policy: microphone=(self)`. See
[App UI Browser Permissions](/developers/apps/app-ui-browser-permissions).
Older manifests that declared `"host_api": { "audio": ["session"] }` are
normalized on ingest — `microphone` is added to `browser_permissions` for
them, so published voice Apps keep working without a republish.

`llm: "agent"` runs a sandbox agent session; the session's tool surface
follows [`ui.host_api.agent.tools`](/developers/apps/llm-and-agent#1-what-you-declare)
(server-side tools need no declaration).

## A complete push-to-talk loop

```js
let vs, mic, player, talking = false;

async function start() {
  // 1. Microphone first: a denied permission must not leave a session open.
  mic = anna.audio.mic({
    sampleRate: 16000,
    onChunk: (pcm16) => { if (talking && vs) vs.sendAudio(pcm16); },
  });
  await mic.start();        // permission prompt (needs a secure context)
  mic.setMuted(true);       // push-to-talk gate — emit nothing until pressed

  // 2. Open the session. Resolves when the host's ASR/TTS are ready.
  vs = await anna.audio.session({
    llm: "agent",
    language: "zh",
    system: "You are a concise in-game coach. One or two short sentences.",
    context: JSON.stringify(gameState),     // ≤ 4 KB
    maxDurationSec: 1800,                   // ≤ 3 h, clamped by the host
  });

  // 3. Player at the host's output format (24 kHz mono PCM16 today).
  player = anna.audio.player({ sampleRate: vs.audioConfig.sample_rate });

  vs.on("asr_partial", ({ text }) => live.textContent = text);
  vs.on("asr_final",   ({ text }) => transcript.add("user", text));
  vs.on("llm_partial", ({ text }) => reply.textContent += text);
  vs.on("llm_done",    ({ text }) => transcript.add("anna", text));
  vs.on("tts_audio",   ({ audio }) => player.enqueue(audio));   // base64 PCM
  vs.on("tts_done",    () => player.flush());
  vs.on("interrupted", () => player.stop());                    // barge-in / high-priority say
  vs.on("quota_warning", ({ message }) => toast(message));
  vs.on("error",       ({ code, message }) => console.warn(code, message));
  vs.on("ended",       (usage) => { cleanup(); console.log(usage); });
}

ptt.onpointerdown = () => { talking = true;  mic.setMuted(false); };
ptt.onpointerup   = () => { talking = false; mic.setMuted(true); vs.flushAudio(); };

// Live context: replace whenever your state changes (cheap — no LLM call).
setInterval(() => vs && vs.setContext(JSON.stringify(gameState)), 1000);

// TTS-only alert that pre-empts whatever is playing.
function alert(text) { return vs.say(text, { priority: "high" }); }

async function stop() {
  const usage = await vs.end();   // { duration, total_asr_seconds, total_tts_characters, reason }
  mic.stop(); player.destroy();
}
```

Three details that are easy to get wrong:

- **Call `flushAudio()` when the button is released.** Streaming ASR only
  finalizes a sentence after it hears trailing *silence*; once you stop sending
  frames the pending half-sentence would never become `asr_final`. `flushAudio()`
  finalizes it immediately (the demo measures ~0.5 s). You can resume sending
  right away: audio sent after it belongs to the next sentence, and none is
  dropped.
- **Expect `asr_paused` / `asr_resumed`.** After `vs.asrIdleTimeoutSec` (15 s)
  without audio the host parks the recogniser; your next `sendAudio` rebuilds it
  transparently (~0.3–0.6 s added to the first word). Nothing to handle — show a
  status if you like. If the recogniser cannot be rebuilt you get an `asr_error`
  and the session stays open: the host retries on your next audio, waiting 1 s
  at first and up to 15 s between attempts. Audio sent in between is not
  transcribed, so tell the user captions are interrupted until `asr_resumed`.
- **`interrupted` fires for barge-in and for a pre-empting `say`, not for your
  own `interrupt()`** — stop your player yourself after calling it.

## Configuration

| Field | Default | Notes |
|---|---|---|
| `llm` | `"agent"` | `"agent"` = your App's agent session (server-minted, 2 h token auto-refreshed; 30 min idle TTL — after a long silence the next turn transparently starts a fresh history). `"conversation"` = one of the user's durable conversations (needs `conversation_uuid`). `"none"` = ASR + `say()` only. |
| `conversation_uuid` | — | Required for `llm: "conversation"`: a conversation your App owns (from [`conversation.list` / `conversation.create`](/developers/apps/app-ui-conversation)). |
| `submode`, `fixed_client_id` | `"auto"` | Same as `anna.agent.session`. `llm: "agent"` only. |
| `system` | — | System prompt for `llm: "agent"`, ≤ 8 KB. The live context is appended inside a `<live_context>` fence on every run. |
| `context` | — | Initial live context, ≤ 4 KB; same semantics as `setContext()`. Used by `llm: "agent"` only. |
| `voice`, `language`, `speed` | model default / `zh` / `1.0` | Voice must exist on the resolved TTS model (`llm.catalog({serviceType:'tts'})`); unknown voices fall back to the default and the effective one is echoed in `vs.models.voice`. Apps **cannot** choose ASR/TTS models — the user's realtime-model preferences apply. |
| `maxDurationSec` | host cap (3 h) | Clamped; effective value in `vs.maxDurationSec`. On expiry: `error{code:"session_timeout"}` then `ended` — reopen if you need more. |

`VoiceSession` exposes `sessionId`, `audioConfig`, `models`, `maxDurationSec`,
`asrIdleTimeoutSec`, `ended`, `usage`, and `on("*", (event, payload) => …)` for
a catch-all. Full field-level detail: [`audio.session` in the Reference](/developers/reference/host-api-audio).

## Events

| Event | Payload | When |
|---|---|---|
| `asr_partial` / `asr_final` | `{text}` | Live transcript; `asr_final` is one sentence and triggers the LLM (if any). |
| `llm_start` / `llm_partial` / `llm_done` | `{user_text}` / `{text}` / `{text}` | Reply streaming (`llm: "agent"` and `llm: "conversation"`). |
| `tts_audio` / `tts_done` | `{audio: base64 PCM16}` / `{}` | Feed `player.enqueue` / `player.flush`. |
| `interrupted` | `{source: "barge_in" \| "say"}` | Current reply + TTS were cut; `player.stop()`. |
| `say_start` / `say_done` | `{say_id, chars}` / `{say_id, status: done \| interrupted \| replaced \| error}` | Lifecycle of `say()`. |
| `context_updated` | `{chars}` | `setContext` accepted. |
| `asr_paused` / `asr_resumed` | `{idle_sec \| reason}` / `{reconnect_ms}` | Idle management (see above). |
| `quota_warning` | `{message}` | CU pool low (checked every 60 s). |
| `error` | `{code, message}` | Non-fatal unless followed by `ended` — see codes below. |
| `ended` | `{duration, total_asr_seconds, total_tts_characters, reason}` | Terminal; also resolves `end()`. |

## `say()` semantics

`vs.say(text, { priority, interrupt })` → `{sayId}`; text ≤ 1000 characters.

- `priority: "high"` or `interrupt: true` → the current reply/TTS is cut
  (`interrupted{source:"say"}`) and the text plays immediately.
- `priority: "normal"` → plays now if idle, otherwise waits in the server's
  **single** pending slot; a newer normal `say` replaces an older waiting one
  (`say_done{status:"replaced"}`). Any interruption (barge-in, `interrupt()`,
  a high-priority say) drops the pending say (`status:"interrupted"`).
- Need ordered multi-item playback? Keep the queue in your App and issue the
  next `say` on `say_done` — the host guarantees only *no overlap*.

`say` is billed like any TTS (`APP_TTS` per character); first audio typically
arrives well under a second because no LLM is involved.

## Talking to a durable conversation

`llm: "conversation"` answers each spoken sentence inside one of the user's
[durable conversations](/developers/apps/app-ui-conversation) instead of a
sandbox agent session — the reply comes from the user's own agent, with their
memory, persona and tools, and **every spoken turn is persisted in that
conversation's history**.

```js
const { conversations } = await anna.conversation.list();
const conversation = conversations[0] ?? (await anna.conversation.create({}));
const vs = await anna.audio.session({
  llm: "conversation",
  conversation_uuid: conversation.uuid,
  language: "en",
});
```

What differs from `llm: "agent"`:

- **Declaration.** The manifest must set `ui.host_api.conversation: true`
  (plus `microphone` in `browser_permissions`, as for any voice session).
  Without it the open is rejected with `conversation_not_declared`.
- **Ownership.** `conversation_uuid` must be a conversation your App can
  reach through `conversation.*`; anything else is rejected with `not_found`.
  A missing `conversation_uuid` is `invalid_arg`.
- **The conversation decides the model and the prompt.** `system`, `submode`
  and `fixed_client_id` do not apply, and the live context (`context` /
  `setContext()`) is accepted but **not** passed to the model. `say()` works
  as usual.
- **Voice turns are not attachable.** While a call is active
  `conversation.status` reports a running task without a `stream_id`; render
  the call from the `llm_*` events and reload `conversation.messages` when it
  ends — see [Recovering a run](/developers/apps/app-ui-conversation#recovering-a-run).
- **Billing.** ASR and TTS are billed to the voice session as below; the reply
  itself is billed as a turn of that conversation.
- **Not mocked locally.** The `anna-app dev` voice relay only knows `agent`
  and `none` and rejects `llm: "conversation"` with `invalid_request` — test
  this mode against the platform.

## Multiple live transcripts in one window

Open one `llm: "none"` session per audio track to know where every line came
from, even when people talk over each other. A meeting App, for example,
transcribes the microphone and the audio of a shared tab separately:

```js
// manifest ui.browser_permissions: ["microphone", "display-capture"]
async function openCaptions(source) {
  const vs = await anna.audio.session({ llm: "none", language: "en" });
  let startedAt = null;
  vs.on("asr_partial", ({ text }) => {
    startedAt ??= Date.now();
    renderLive(source, text);
  });
  vs.on("asr_final", ({ text }) => {
    addLine({ source, text, at: startedAt ?? Date.now() });
    startedAt = null;
  });
  return vs;
}

const mic = await openCaptions("microphone");
let shared = null;
try {
  shared = await openCaptions("shared");
} catch (e) {
  if (e.code !== "concurrency_limit") throw e;
  // An older host allows one session: mix the tracks and label the source as unknown.
}

// Send each track's 16 kHz PCM16 to its own session only:
//   mic.sendAudio(micPcm16);  shared?.sendAudio(sharedPcm16);

async function stopSharing() {
  stopSharedCapture();      // 1. stop sending audio
  await shared?.end();      // 2. its last asr_final arrives before this resolves
  shared = null;            //    the microphone captions keep running
}
```

- **Detecting support** is opening the second session, as above. It happens
  before you send any audio, and an idle session costs nothing. Users who
  already had Anna open when the host was updated need to refresh the page.
- **Merge the tracks by when a sentence started** — the arrival of its first
  `asr_partial` (`at` above), not of its `asr_final`.
- **`end()` a track you are done with; `flushAudio()` one you will resume.**
  With `llm: "none"`, `end()` waits up to about a second for the last words.
  Do not open and close sessions to mute a track — just stop sending audio.
- **Avoid echo.** With loudspeakers the microphone also picks up the meeting
  audio and you get every line twice. Suggest headphones, and keep
  `echoCancellation` on.
- **Shared audio depends on the browser.** The user has to tick "share audio"
  in the browser's dialog, and mobile WebViews cannot capture it. If
  `getDisplayMedia` returns no audio track, open the microphone session only.
- **Several `agent` / `conversation` sessions** also work, but their voices
  overlap unless your App queues playback, and two of them should not use the
  same `conversation_uuid`.
- **Tell participants they are being transcribed**, and follow the recording
  laws that apply to them.

## Live context: what to put in, what to keep out

`setContext` is the right place for *facts the model needs to answer the next
question*: a compact JSON digest of the current state, the selected item, the
last few events. Keep it small (≤ 4 KB; a few hundred bytes is typical) and
replace it whenever it changes — it costs nothing until the next utterance.

The host wraps it in a `<live_context>…</live_context>` fence appended to your
`system` prompt, prefixed with a comment telling the model to treat the block
as data for this turn only, and it never enters the conversation history. The
composed prompt then goes through the same guard as every App system prompt:
boundary-forging tokens (`<system>`, `</system>`, `<safety`,
`<app_system_prompt>`, `system:`) make the turn fail with
`error{code:"processing_error"}`, and the agent builder html-escapes the
whole block before the model sees it, so markup inside your context is inert.
Two rules:

- **Do not put instructions the user cannot see in `context`.** It is data,
  not a hidden prompt; using it to steer the model behind the user's back
  fails review.
- **Do not put the user's own speech in it.** The transcript already is the
  conversation; duplicating it confuses the model.

## Cost model — only what you send is billed

ASR is billed on the usage the recognition model reports (`APP_STT`), TTS per
synthesised character (`APP_TTS`); LLM turns are billed by the agent session
(or, for `llm: "conversation"`, by the conversation) as usual. A session that
is open but receives no audio costs **nothing**.

What counts as usage depends on the user's recognition model:

- **The default model is billed per token.** Silence adds almost nothing.
- **Duration-billed models charge for elapsed audio**, including the pauses
  between two sentences.

So:

- Send only the audio you need transcribed: gate `sendAudio` behind
  push-to-talk or your own wake-word / VAD (`mic.onLevel(rms)` is a cheap
  input). Your App can't choose the recognition model, so don't assume silence
  is free.
- Use `llm: "none"` when you only need `say()` or raw transcripts.
- `end()` returns `{total_asr_seconds, total_tts_characters}` — show it to users
  in long sessions, and watch `quota_warning`. `total_asr_seconds` is the length
  of the recognised speech, **not** the billed amount.

## Errors

Open-time failures reject the `anna.audio.session()` promise with `error.code`;
runtime failures arrive as `error` events.

| Code | Meaning |
|---|---|
| `permission_denied` | Window not yours / inactive |
| `not_granted` | App not installed, disabled by the user, or no active subscription |
| `concurrency_limit` | Older hosts only: they allow one session per window. Refresh the page, or fall back to a single session |
| `not_supported` | Host feature flag off, or no WebSocket in this page |
| `quota_exhausted` | CU pool empty (at open or during the periodic check) |
| `asr_not_available` / `tts_not_available` | No realtime ASR / TTS model routable for this user |
| `invalid_request` | Bad `llm`, empty `say` text, message before start |
| `conversation_not_declared` | `llm: "conversation"` without `ui.host_api.conversation: true` in the manifest |
| `not_found` / `invalid_arg` | `llm: "conversation"` with a `conversation_uuid` your App does not own / without one |
| `context_too_large` / `system_too_large` / `say_too_long` | 4 KB / 8 KB / 1000-char caps (`setContext` / `say` are rejected client-side by the SDK; `system` is checked by the host at open) |
| `session_timeout` | `maxDurationSec` reached; `ended` follows |
| `asr_error` / `tts_error` / `tts_peer_closed` / `tts_upstream_error` / `llm_timeout` / `processing_error` | Provider failure during a turn; the session normally survives |
| `internal_error` | Unexpected host failure; socket closes (1011) and `ended` fires |
| `timeout` / `network` / `closed` | Bridge-level: no start within 15 s, socket error, window torn down |

## Mobile

Inside the Anna mobile app the same code runs, with two differences:

- **Foreground only.** iOS WKWebView suspends `getUserMedia` and timers when
  the app leaves the foreground; the shell forwards React-Native `AppState`
  as the host event `host.app_state {state: "active" | "inactive" | "background"}`.
  Release push-to-talk and `end()` (or at least stop sending) on anything but
  `active`:

  ```js
  anna.on("host.app_state", ({ state }) => { if (state !== "active" && vs) vs.end(); });
  ```

- **Permissions are pre-warmed.** When your session opens, the shell requests
  the OS microphone permission and switches the audio session to
  record-and-play; your in-iframe `getUserMedia` then resolves without a second
  prompt on iOS 15+. Android needs a development build of the Anna app (Expo Go
  cannot grant WebView microphone access).

See [Mobile Support](/developers/apps/app-mobile) for the rest of the mobile
checklist.

## Local development

`anna-app dev` (CLI ≥ 0.1.59) mocks the relay in the harness: browser
`SpeechRecognition` stands in for ASR, your local `agent.session` for the LLM,
`speechSynthesis` for TTS. Event names and payload shapes match production, so
the loop above runs unchanged; latency, voices and `tts_audio` PCM are **not**
representative — verify those on staging. With CLI ≥ 0.1.78 a window can hold
several sessions. `SpeechRecognition` only hears the system microphone, so one
session at a time gets real transcripts; the others answer `flushAudio()` /
`end()` with a placeholder `asr_final` such as `[mock] 2.0s of audio`. `llm: "conversation"` is not
available in the harness (`invalid_request`).

The reference App is
[`anna-app-voice-demo`](https://github.com/whtcjdtc2007/anna-executa-examples/tree/main/examples/anna-app-voice-demo)
(push-to-talk, auto-updating context, `say` normal/high, barge-in, first-audio
timing and the usage summary).

## See also

- [App UI Media](/developers/apps/app-ui-media) — the synchronous `audio.speak` / `audio.transcribe` surface
- [LLM & Agent](/developers/apps/llm-and-agent) — agent sessions, submodes, tool surface
- [Durable conversations](/developers/apps/app-ui-conversation) — the `conversation.*` surface behind `llm: "conversation"`
- [App UI Host API](/developers/apps/app-ui-host-api) — envelope, generic errors
- [Reference · `audio.*`](/developers/reference/host-api-audio) — every field, event and limit
