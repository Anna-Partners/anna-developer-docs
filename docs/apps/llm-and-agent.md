---
title: "App-Side LLM & Agent API"
description: "Call llm.complete and run a multi-turn agent session from inside your bundled app."
section: apps
slug: llm-and-agent
order: 16
updated: 2027-01-01
estimated_minutes: 9
category: "App UI"
---

> **Audience:** app authors who want their bundled iframe / SPA to call
> the LLM (`anna.llm.complete`) or run a stateful tool-using agent
> (`anna.agent.session(...)`) from JavaScript.
>
> **Companion:** [Local dev with --llm](local-dev-llm.md) explains how to
> wire a developer PAT so these APIs work outside the desktop client.

This page covers what runs **inside the iframe**. For the auto-injected
UI orchestration tools (`open_app_view` / `update_app_view`), see
[App UI LLM Integration](app-ui-llm.md) — that's a separate, host-side
mechanism.

---

## 1. What you declare

`anna.llm.*` and `anna.agent.session(...)` — both submodes, `auto` and
`fixed` — are available to every installed, enabled App. There is no
`host_api` method list and no user toggle; the user's CU quota is the usage
gate. The one declaration that matters here is the **local-device tool
list** for sandbox agent sessions:

```json
{
  "ui": {
    "bundle": { "entry": "index.html" },
    "views": [{ "name": "main", "default": true }],
    "host_api": {
      "agent": { "tools": ["fs_read_file", "exec_run"] }
    }
  }
}
```

`fixed` sessions bind to one of the **current user's** registered Anna
Agent clients — `fixed_client_id` must belong to the user (otherwise
`-32004 invalid request`); an offline client is accepted with a warning.

**An `auto` session can come back as `fixed`** (host **1.1.0-beta.277** or
later). When the user opened your App on a particular Agent with **Open
with**, an `auto` session that can act on the user's machine — it has
`fs_*`, `exec_run`, `browser_*` or another tool you declared in
`ui.host_api.agent.tools` — is created as `fixed` to
[the window's Agent](/developers/apps/app-ui-sdk#the-windows-agent), so its
tools run where the window's Executas run. `submode` and `fixed_client_id` in
the reply say what you got. The session stays on that Agent when you resume it
from another window. Sessions with only server-side tools or your own custom
tools are not affected.

### 1.1 Tool surface — declaration is consent

The effective tool set of a sandbox agent session is a pure intersection,
identical for every user of the same app version:

```
effective = requested ∩ (server_side ∪ (host_kit ∩ ui.host_api.agent.tools))
```

- **Server-side tools need no declaration.** `doc_read`, `sheet_read`,
  `web_search`, … run on the platform and have no local side effects; every
  session can request them.
- **Host-kit tools must be declared.** `fs_*`, `exec_run*`, `browser_*`
  execute on the user's own machine; only those listed in `agent.tools`
  resolve. They also need the user's agent to be online. Declaring any of
  them adds a *Local device access* line to the App's Store summary and is
  what reviewers look at.
- **`["*"]` wildcard.** `"tools": ["*"]` (must be the sole element) means
  every host-kit tool, present and future. Prefer enumerating the tools you
  actually use — a smaller surface and more precise `agent.session.catalog`
  diagnostics.
- **`inherit_host_tools` is retired for app sessions.** Requests carrying
  it are accepted and ignored (the run emits an `INHERIT_IGNORED` warning
  frame). Declare the tools you need instead.
- **Debugging an empty tool set.** `agent.session.catalog()` returns
  `{ platform_tools: [{ name, description, dev_safe, risk_group, declared_in_manifest, eligible, blocked_by? }], manifest_declared, declared_wildcard }` —
  a host-kit tool you forgot to declare shows `blocked_by: "manifest"`.

---

## 2. `anna.llm.complete(req)` — single shot

Stateless completion. Counts against the user's quota; uses the user's
default model.

```js
const reply = await window.anna.llm.complete({
  messages: [
    { role: "user", content: { type: "text", text: "Say hi" } },
  ],
  maxTokens: 256,
  // thinking: true | { effort: "low" }  — opt in to reasoning; off by default (§3.2b)
});
console.log(reply.role, reply.content.text, reply.usage.totalTokens);
```

Response shape:

```ts
{
  role: "assistant",
  content: { type: "text", text: string },
  model: string,
  stopReason: "endTurn" | "maxTokens" | "contentFilter" | "toolUse",
  usage: { inputTokens: number, outputTokens: number, totalTokens: number,
           reasoningTokens?: number },   // only when the provider reports it
  _meta: {
    provider: string | null,
    latencyMs: number,
    quotaConsumed: number,
    // effective output cap actually applied to this call:
    maxTokens: { requested: number | null, effective: number,
                 limitedBy: "request" | "model" | "transport" | "default" },
    // thinking / reasoning control actually applied (§3.2b):
    thinking: { requested: boolean | object | null,
                effective: { enabled: boolean, effort?: string, budgetTokens?: number },
                applied: boolean, reason: string, warning?: string,
                reasoning?: string, reasoningTruncated?: boolean },
  },
}
```

`stopReason` maps the provider's real `finish_reason`: `"maxTokens"` means
the output was **truncated** at the effective cap — detect it and continue
programmatically instead of shipping half a document. Unknown provider
reasons fall back to `"endTurn"`.

### 2.0 Output caps — sync 8 192 / stream 65 536

There is no per-app "max tokens" setting to configure. The effective output
cap is resolved per call:

```
effective = min(maxTokens ?? model output cap, model output cap, path ceiling)
```

- **`llm.complete`** rides a held HTTP request → path ceiling **8 192**.
- **`llm.stream`** delivers frames over the push channel → ceiling **65 536**.
- Omitting `maxTokens` means "the model's own output cap" (host ≥ 1.1.0-beta.200;
  earlier hosts applied a fixed 8 192 default). On `llm.stream` the worst-case
  quota precheck follows that larger cap — low-balance users should pass an
  explicit, smaller `maxTokens` or retry from the 429 `data.requiredCu`.
- The resolved cap is echoed in `_meta.maxTokens` (`limitedBy` ∈
  `request | model | transport` tells you which constraint won), so clamping
  is never silent.
- On thinking models the cap **includes reasoning tokens** (DashScope / Qwen
  count them inside `max_tokens`). Programmatic calls run with thinking
  **off** by default — see [§3.2b](#32b-thinking-models-thinking) before you
  opt in with a small `maxTokens`.

**Long outputs belong on `llm.stream`.** With `@anna-ai/app-runtime`
≥ 0.17.0 you don't even need to switch calls: `llm.complete` with
`maxTokens > 8192` is transparently delivered over the streaming channel
and resolves with the identical single-result shape.

**Errors** are thrown as `HostRpcError`:

| `error.code` | When |
|---|---|
| `not_implemented` | Host runtime didn't wire this method (e.g. local harness with `--no-llm`) |
| `quota_exceeded` | User has hit their daily/per-app cap |
| `invalid_arg` | Missing/empty `messages`, bad role, etc. |

### 2.0a Image inputs (MCP image blocks)

`messages[].content` also accepts MCP **image blocks**, so the model can
see an image in the same stateless completion — no session required:

```js
// FileReader.readAsDataURL(file) → "data:image/png;base64,AAAA…"
const b64 = dataUrl.split(",")[1];         // raw base64 (or send the data: URI whole)

const reply = await window.anna.llm.complete({
  messages: [
    {
      role: "user",
      content: [
        { type: "text",  text: "What is in this image?" },
        { type: "image", data: b64, mimeType: "image/png" },
      ],
    },
  ],
  maxTokens: 512,
});
```

Rules and semantics:

- Block shapes: `{ type: "image", data: "<raw base64>", mimeType: "image/png" }`,
  `data` as a full `data:` URI (`mimeType` optional), or
  `{ type: "image", url: "https://…" }` (public HTTPS only — SSRF guard).
- Same media rules as session attachments: `image/jpeg|png|gif|webp|bmp|svg+xml`,
  ≤ 20 MB per image.
- Text and images may share one content array (as above) **or** sit in
  separate consecutive `user` messages — both work. Image blocks are only
  allowed in `user` messages.
- The resolved model must be vision-capable, or the call fails fast with
  `errorCode: "APP_MODEL_NOT_VISION_CAPABLE"` — pick a vision model via
  `modelPreferences` (e.g. `{ hints: [{ name: "gemini" }] }`). Images are
  **never** silently dropped; unknown block types are rejected as invalid.
- Works identically on `anna.llm.stream` and on the plugin-side
  `agent/complete` reverse RPC. The plugin-side `sampling/createMessage`
  remains **text-only** and rejects image blocks — use `agent/complete`
  there instead.

---

## 3. `anna.agent.session(...)` — multi-turn tool-using agent

A **session** holds memory + access to a curated set of executa tools.
Ideal for chat-like UX or research workflows.

```js
// 1. Create (mints app_session_token; one per submode per window).
const sess = await window.anna.agent.session({
  submode: "auto",            // host picks the best tool list
  // submode: "fixed", fixed_client_id: "desktop-main"  // pin to one executa
});

// 2. Run a turn — returns a stream you can iterate.
const stream = sess.run({ content: "Find me 3 lunch options nearby" });
for await (const frame of stream) {
  // Status frames carry frame.event ∈ "queued" | "started" | "keepalive"
  //   | "run_meta" | "context" | "error" | "end". Token frames are tagged
  //   frame.event === "sse" and carry an OpenAI-style chunk.
  if (frame.event === "sse") {
    const delta = frame.choices?.[0]?.delta;
    if (delta?.content) render(delta.content);          // streamed token text
    // Final usage arrives at delta.task_complete.token_usage.
  }
  if (frame.event === "end") break;   // terminal { event: "end", run_id }, done=true
}

// 3. Optional: history, cancel, delete, list, refresh.
const past = await sess.history();
await sess.cancel(stream.runId);
await sess.delete();
```

### 3.0a Native image inputs (`attachments`)

`run()` accepts an optional `attachments` array so the session's model can
**see images directly** in the same inference as your prompt — no
`upload_local_file` → `analyze_image` tool round-trips, no lossy text
description in between:

```js
const stream = sess.run({
  content: "Check these slides for text overflow or layout issues.",
  attachments: [
    { type: "image/png", url: "https://example.com/slide-1.png" },
    { type: "image/png", url: "https://example.com/slide-2.png", detail: "high" },
    // base64 works too — the host uploads it to storage for you:
    { type: "image/jpeg", data: "<base64 or data: URI>", filename: "photo.jpg" },
  ],
});
```

Rules and semantics:

- **Images only** for now (`image/jpeg|png|gif|webp|bmp|svg+xml`), max **6**
  per run, ≤ 20 MB each. `url` and `data` are mutually exclusive per item.
- `url` must be a **public HTTPS** address (private/internal hosts are
  rejected — SSRF guard). For local files, read them in your app and send
  base64 `data` instead; the platform never reads paths out of `content`.
- Images are visible to the model **for the current run only**. Presigned
  URLs expire and history is stripped of image payloads, so re-attach the
  image if a later turn needs to look at it again.
- The selected model must be vision-capable, or the run fails fast with
  `errorCode: "APP_MODEL_NOT_VISION_CAPABLE"`. Combine with per-run
  `modelPreferences` (e.g. `{ hints: [{ name: "gemini" }] }`) to pick a
  vision model. There is **no** silent fallback to `analyze_image`.
- **Know before you send.** `anna.llm.catalog({ serviceType: "text" })` lists
  the text models with what a model picker needs:

  ```js
  const { models } = await anna.llm.catalog({ serviceType: "text" });
  // models[].modelName, displayName
  // models[].isUserPreferred             → the user's own model: what a call without modelPreferences runs on
  // models[].capabilities.supportsVision → the very test a run with images must pass
  // models[].capabilities                → { contextLength, maxOutputTokens, supportsFunctionCalling,
  //                                          supportsStructuredOutput, thinking }   (thinking: §3.2b)
  // models[].pricing                     → { unit: "per_million_tokens", inputCU, outputCU,
  //                                          costMultiplier }   // the ×N the platform shows next to a model
  ```

  To run on the model the user picked, pass its full `modelName` as the hint:
  a full name selects exactly that model, while a part of one selects the
  first model whose name contains it
  ([Model selection](/developers/tools/executa-sampling#model-selection-precedence)).

  Refuse an image for a model whose `supportsVision` is `false` instead of
  letting the run fail. `costMultiplier`, a `supportsVision` that matches the
  run's own check, and an `isUserPreferred` that names the user's model are
  from host 1.1.0-beta.255.
- The same field works on the plugin path: `session.run(content,
  attachments=[...])` in the Python `executa_sdk`, and in the raw
  `POST /copilot/app/agent` body.

The `session({...})` result also carries lifecycle metadata so you can
schedule work around the session's deadlines:

```js
const sess = await window.anna.agent.session({ submode: "auto" });
sess.expiresAt;        // ISO-8601 — the authoritative idle deadline
sess.maxLifetimeAt;    // ISO-8601 — the absolute cap (created_at + max lifetime)
sess.idleTtlSeconds;   // e.g. 1800 — how long the window slides on each activity
sess.appSessionUuid;   // persist THIS (not the token) to resume later
```

### 3.0 Session lifetime — sliding idle window

A session is alive while **both** hold:

1. **Idle window**: it has been active within the last `idleTtlSeconds`
   (agent: 30 min, complete: 15 min by default). Every `run()` slides the
   window forward.
2. **Hard cap**: it is younger than its absolute max lifetime (agent: 24 h,
   complete: 1 h by default). Activity cannot extend a session past this.

`expiresAt = min(now + idleTtl, createdAt + maxLifetime)`.

**Persistent sessions** (SDK ≥ 0.34.0). A session the user comes back to —
a project, a long-running task — is created with `persistent: true`:

```js
const sess = await window.anna.agent.session({ submode: "auto", persistent: true });
sess.persistent;   // true
```

| | default | `persistent: true` |
|---|---|---|
| Idle window | 30 minutes | **30 days** |
| Hard cap | 24 hours | **none** |
| Sliding, `refresh()`, `delete()`, token lifecycle | — | the same |

A persistent session lives as long as it is used at least once every 30
days; `delete()` it when its owner is done. Only agent sessions can be
persistent. A host that predates the option would silently create an
ordinary 24-hour session, so the SDK checks the reply, deletes the session
and rejects with `not_supported` instead.

Every agent session — persistent or not — manages its own context. The
context is append-only: what was sent to the model is sent again unchanged,
with the new steps after it, so each provider's automatic prompt caching hits
on the unchanged prefix (the platform places no cache markers of its own).
Only when the request approaches the model's context window is it compacted:
the older part is summarized (the same compaction the user's own
conversations get) and the recent part is kept as it was. A tool call that
was cut short by an interrupted run is repaired before the next one. This
also happens **inside** one run: a run of hundreds of tool calls is compacted
as it goes, and the user message that started it is always sent as it was
written. A long session does not end in a context-length error. The point of
compaction is a share of the model's window — see
[§3.7](#37-context-usage-the-context-and-compacting-frames) for how to watch
it.

When a session crosses either deadline it is **expired**. Expired sessions
no longer count toward your concurrency/quota (the host reaps them
automatically — see §4), and any call referencing one fails with
`APP_SESSION_EXPIRED` (HTTP 410). Create a fresh session to continue.

### 3.05 Resume by uuid (survives reloads & restarts)

Persist `appSessionUuid` (NOT the token — tokens are short-lived and
re-minted on demand). On an iframe reload or a CLI restart, hand the uuid
back to any session operation and the host re-mints a fresh token straight
from the live session row — no stale token required:

```js
// after a reload, the app remembers only the uuid
await window.anna.agent.refresh({ app_session_uuid: saved.uuid });
// → { app_session_uuid, expires_in, expires_at, max_lifetime_at, ... }
// or just call run/cancel/delete with the uuid — they self-heal the token.
```

`refresh` both re-mints the token AND slides the idle window. Use it
proactively (e.g. on a timer at ~80% of `idleTtlSeconds`) to keep a session
warm during long idle periods, or reactively on resume. It fails with
`APP_SESSION_EXPIRED` / `APP_SESSION_REVOKED` only when the underlying
session is genuinely gone.

### 3.06 Enumerate & recover sessions

`anna.agent.list({ include_expired?, limit? })` returns the sessions this
app owns (scoped to your app — never another origin's), newest-first:

```js
const { sessions } = await window.anna.agent.list();
for (const s of sessions) {
  // s.app_session_uuid, s.kind, s.submode, s.expires_at, s.max_lifetime_at, ...
}
```

Use it to rebuild UI after losing in-memory handles (multi-tab, reload), or
to clean up leftovers via `refresh`/`delete`.


### 3.07 Custom tools — your app's own functions as tools

> Host ≥ 1.1.0-beta.250 / `@anna-ai/app-schema` ≥ 0.40.0 /
> `@anna-ai/app-runtime` ≥ 0.33.0 (forum #541).

Platform tools (§1.1) run on the platform or on the user's agent. A **custom
tool** runs in your page: you describe it when you create the session, the
model decides when to call it, and the SDK runs your handler and hands the
result back. The host continues **the same run** — there is no tool loop in
your code.

```js
const session = await window.anna.agent.session({
  submode: "auto",
  tools: [
    {
      name: "replace_text",
      description: "Replace every occurrence of an exact substring in the document.",
      inputSchema: {
        type: "object",
        properties: { find: { type: "string" }, replace: { type: "string" } },
        required: ["find", "replace"],
        additionalProperties: false,
      },
    },
  ],
  toolHandlers: {
    replace_text: ({ find, replace }, { callId, name }) =>
      `Replaced ${documentService.replaceAll(find, replace)} occurrence(s).`,
  },
});

for await (const frame of session.run({ content: "Fix the typos." })) {
  // tokens and progress frames, as with any agent session
}
```

- **`tools`** is plain JSON and goes to the host. It is what the model sees:
  `name`, `description` and an `inputSchema` (JSON Schema, top-level
  `type: "object"`; omit it for a tool with no arguments).
- **`toolHandlers`** stays in the page. `handler(args, { callId, name })` may
  be sync or async.

Custom tools need no manifest entry and no user consent: they run inside your
own page and can do nothing your page could not already do. They are listed
after the platform tools in `granted_tools` and work alongside them.

**What a handler may return**

| Handler does | The model receives |
|---|---|
| returns a string | that text |
| returns `{ content, attachments }` | the text, plus the images as visual input |
| returns any other value | its JSON |
| throws, or the tool has no handler | the error message, as a failed call — the model can correct itself and retry |

`attachments` has the same shape and limits as `session.run({ attachments })`
(§3.0a): `{ type: "image/png", url }` or `{ type, data: "<base64>" }`. A model
without vision gets the text plus a note that the images were omitted.

**Frames of one call**

| Frame | Meaning |
|---|---|
| `{ event: "sse" }` with `delta.tool_start { id, name, input }` | the model picked a tool |
| `{ event: "tool_call", call_id, name, arguments, timeout_ms }` | the call was dispatched to your app — the SDK is running the handler |
| `{ event: "sse" }` with `delta.tool_end { id, name, output, is_error? }` | the host has the result, or the failure |

`call_id` equals the `id` of the matching `tool_start` and `tool_end`; their
relative order with `tool_call` is not guaranteed. Parallel calls each get
their own set. The frames still reach your `for await` loop, so you can draw
progress from them.

**How a call ends**

| Situation | The model sees | Your run sees |
|---|---|---|
| handler returns | the result | `tool_end` |
| handler throws | the error message | `tool_end { is_error: true }` |
| arguments do not match `inputSchema` | the validation error — **your handler is not called** | `tool_end { is_error: true }`, no `tool_call` frame |
| nothing answers within `timeout_ms` (240 s: page closed, handler hung) | `tool '<name>' timed out…` | `tool_end { is_error: true }` |
| `session.cancel()` / `session.delete()` | — (the run stops) | `task_cancelled` |

A call always ends, and the run goes on.

**Things to know**

- **Handlers run when the frame arrives**, exactly once per `call_id`,
  whether or not you iterate the run. Parallel calls run concurrently — make
  handlers safe for that.
- **The tool set is fixed when the session is created.** For other tools,
  create another session. One run can narrow the set by name with
  `session.run({ allowed_tools: [...] })`; `quotaCaps.allowed_tools` at
  create time only filters platform tools.
- **After a reload**, re-bind handlers to the same session — the definitions
  are stored with it: `anna.agent.session.attach(uuid, { toolHandlers })`.
  Calls that were in flight when the page went away time out; the run ends
  normally.
- **Without `toolHandlers`**, handle `tool_call` frames yourself and answer
  with the raw method `agent.session.tool_result`:

  ```js
  await window.anna.agent.session.toolResult({
    app_session_uuid: session.app_session_uuid,
    call_id: frame.call_id,
    content: "1: Hello\n2: World",   // the error message when is_error is true
    // attachments: [{ type: "image/png", data: "<base64>" }],
    // is_error: true,
  });
  // → { accepted: true, truncated: false }
  ```

  The first answer wins. Answering a call that already ended (answered,
  timed out, cancelled) rejects with code `tool_call_not_pending` — ignore it.
- **Older hosts.** A host that predates this feature ignores `tools`.
  `anna.agent.session()` detects that (`granted_tools` lacks your tool names),
  deletes the session and rejects with code `not_supported` — it never leaves
  you with a tool-less agent that makes results up. An SDK older than 0.33.0
  fails with `DataCloneError` when given `toolHandlers`.

**Limits**

| What | Limit |
|---|---|
| `name` | `^[A-Za-z][A-Za-z0-9_]{0,63}$`, unique in the session, not the name of a platform tool |
| `description` | 1–1 024 characters; the same reserved markers as a system prompt are rejected |
| `inputSchema` | valid JSON Schema (2020-12) with top-level `type: "object"`. `pattern` is passed to the model but not enforced by the host; `patternProperties` is rejected; `$ref` resolves inside the schema only |
| all definitions together | 32 KB serialized — they are sent with every model call |
| unknown keys in a definition | rejected |
| arguments of one call | 48 KB — larger calls fail back to the model without reaching your handler |
| result `content` | 50 000 characters; longer is truncated (`truncated: true`), not rejected |
| images | 6 per result, and 6 shown to the model per turn |
| where | agent sessions (`anna.agent.session`, or an Executa's `agent/session.create` — see [Session tools](/developers/tools/executa-agent#session-tools)). Not available for `anna.llm.*` or durable conversations (`anna.conversation.*`) |

A definition that breaks a rule fails the create with `-32004 invalid
request`; the message names the offending item (`tools[2].name …`). There is
no cap on the number of tools, but some model providers limit how many one
request may carry — keep the set small.

**Example**: [`anna-app-session-tools-demo`](https://github.com/whtcjdtc2007/anna-executa-examples/tree/main/examples/anna-app-session-tools-demo)
— a small document editor whose session gets `read_document`, `replace_text`
and `render_preview` (which returns an image).

### 3.1 Each create is a distinct session

Calling `session({ submode, fixed_client_id })` returns a **new**
`app_session_uuid` every time — there is no idempotency collapsing. Two
concurrent `auto` sessions from the same window are two real sessions, which
is what multi-pane / parallel-research UIs need.

If you want to *reuse* a session across re-mounts or reloads, persist its
`appSessionUuid` and resume it via `refresh` (§3.05) — don't rely on
create-time dedupe. Keep your own handle and `delete()` (or let it idle out)
when finished so you don't accumulate sessions.

### 3.2 Stream framing

Each `stream.run()` allocates a `stream_id` (`strm_…`). The host emits
`rpc.stream` events with monotonically increasing `seq` numbers; the SDK
reorders out-of-order frames within a 256-frame buffer. You should **not**
need to deal with this directly — the `for await` loop yields frames in
order and ends after the `done: true` frame.

### 3.2a Per-call output cap & truncation

> Host ≥ 1.1.0-beta.200 / `@anna-ai/app-schema` ≥ 0.30.0 (forum #403).

Two different ceilings are easy to confuse:

- **Session aggregate ceiling** — there is none. The old `quotaCaps.max_tokens_per_call`
  / `max_runs_per_day` keys are accepted and ignored.
- **Per-call output cap** — every model call inside a run is sent with a
  `max_tokens` the platform resolves for you. A long answer that exceeds it is
  cut mid-sentence by the provider; the agent graph still ends normally.

| Call | Per-call cap | Configurable? | Truncation signal |
|---|---|---|---|
| `llm.complete` | `min(maxTokens ?? model cap, model cap, 8 192)` | `maxTokens` | `stopReason === "maxTokens"` |
| `llm.stream` | `min(maxTokens ?? model cap, model cap, 65 536)` | `maxTokens` | terminal frame `stopReason === "maxTokens"` |
| `sess.run(...)` | `min(maxTokens ?? model cap, model cap, 65 536)` **then clamped to the model's context-budget reserve** (10 % of context, ≤ 65 536) — e.g. 65 536 on 1M-context models, 20 000 on 200K-context models | `maxTokens` can only **lower** it | `task_complete.truncated` (= `stop_reason === "maxTokens"`) |

The effective value for a run is published **before any token** in the
`run_meta` frame as `max_output_tokens` (alongside `thinking`, the reasoning
control actually applied — [§3.2b](#32b-thinking-models-thinking)), and the
terminal `task_complete` delta tells you whether the final assistant message
hit it:

```js
let cap = null;
for await (const frame of sess.run({ content: prompt, maxTokens: 16384 })) {
  if (frame.event === "run_meta") cap = frame.max_output_tokens;
  const tc = frame.choices?.[0]?.delta?.task_complete;
  if (!tc) continue;
  // tc.status is "completed" even when truncated — the graph finished normally.
  if (tc.truncated) {
    // tc.stop_reason === "maxTokens"; tc.token_usage.total_completion_tokens ≈ cap
    await continueFrom(sess, lastChunkOf(accumulatedText));
  }
}
```

`stop_reason` shares the `llm.complete` `stopReason` set
(`endTurn | maxTokens | contentFilter | toolUse`). Hosts older than beta.200
omit all three fields — and between beta.179 and beta.199 every agent call
was silently capped at 8 192 tokens with no signal at all.

**Long structured outputs** (slide decks, multi-file scaffolds, big HTML):

1. **One artefact per run** — one slide / one file per `sess.run(...)`; keep each
   well under `run_meta.max_output_tokens`.
2. **Detect and continue** — on `truncated`, send a follow-up turn in the same
   session (`"Continue exactly from: <last ~200 chars>"`) and stitch on the app
   side. Note `history()` stores the truncated text as-is.
3. **Pure generation → `llm.stream`** — if you don't need tools, `llm.stream`
   gives you the 65 536 ceiling without the context-budget clamp, an explicit
   `maxTokens`, and `stopReason`.

### 3.2b Thinking models (`thinking`)

> `@anna-ai/app-schema` ≥ 0.32.0 / `@anna-ai/app-runtime` ≥ 0.27.0 (forum #454).
> Older hosts ignore the field (dispatcher `additionalProperties: true`) —
> feature-detect via the presence of `_meta.thinking`.

Reasoning models (Qwen3, DeepSeek-R1, GPT-5.x, Claude extended thinking,
Gemini 2.5+) spend part of the output budget on **hidden reasoning tokens**.
On DashScope / Qwen those tokens count **inside `maxTokens`**, so a
`maxTokens: 700` call can come back with `stopReason: "maxTokens"`, an empty
`content.text` and a 40–50 s latency that looks like a cold start.

All three calls accept the same optional `thinking` field, at the same level
as `maxTokens` / `temperature`:

```ts
thinking?: boolean | {
  enabled?: boolean,        // defaults to true when effort / budgetTokens is set
  effort?: "minimal" | "low" | "medium" | "high" | "xhigh" | "max",
  budgetTokens?: number,    // reasoning-token cap on providers that support one
  includeReasoning?: boolean, // return the reasoning text (see below)
}
```

| Call | Default when omitted | Echo |
|---|---|---|
| `llm.complete` | **off** (when the model can disable it) | `_meta.thinking` |
| `llm.stream` | **off** (when the model can disable it) | terminal frame `_meta.thinking` |
| `sess.run(...)` | **provider default** (agents benefit from reasoning; matches main chat) | `run_meta.thinking` |

- `thinking: true` / `{ effort: "low" }` opts a programmatic call in;
  `thinking: false` forces it off (also on `sess.run`).
- Models with **mandatory** reasoning cannot be disabled: the host leaves them
  untouched and reports `effective.enabled: true, reason: "mandatory"`, plus
  a `warning` when `maxTokens` is below the thinking floor.
- `reason` ∈ `default_off | requested | mandatory | unsupported_model |
  unknown_provider | provider_default | effort_ignored_budget_wins`;
  `applied` tells you whether a control parameter was actually sent upstream.
- `usage.reasoningTokens` is **additive** and present only when the provider
  reports it (never `0` as a placeholder).
- `includeReasoning: true` returns the reasoning text in
  `_meta.thinking.reasoning` (`reasoningTruncated` flags a cut). On
  `llm.stream` it additionally emits `{ event: "reasoning_token", text }`
  frames before the first `model_token` — an additive frame kind, only sent
  when you asked for it; ignore unknown `event` values to stay forward-compatible.
- Invalid shapes fail fast with `APP_INVALID_REQUEST` (`thinking.effort must be
  one of minimal, low, medium, high, xhigh, max`, …).
- **A run that thinks is not silent.** On `sess.run` (and in
  `anna.agent.onRunFrame`) the thought streams as `{ event: "sse" }` chunks
  whose `delta` has `thinking_meta`, then `thinking` (a piece of text), then
  `thinking_done` — all before the first `delta.content`. The arguments of a
  tool call stream the same way before its `tool_start`:
  `delta.tool_calls: [{ index, function: { name, arguments } }]`, the name
  in a call's first chunk, more `arguments` in the rest. A long thought or
  a whole file written as one argument takes minutes; draw progress from
  these chunks instead of leaving the user with a spinner.

**Detecting "reasoning ate the budget"** — the programmatic rule, worth a
retry with `thinking: false` or a larger `maxTokens`:

```js
const r = await window.anna.llm.complete({ messages, maxTokens: 700, thinking: true });
const visible = r.usage.outputTokens - (r.usage.reasoningTokens ?? 0);
if (r.stopReason === "maxTokens" && visible <= 0) {
  // reasoning consumed the whole budget — retry without thinking or raise the cap
  return window.anna.llm.complete({ messages, maxTokens: 700, thinking: false });
}
```

### 3.3 Concurrency

There is no fixed per-window session cap — create as many concurrent
sessions as your workflow needs. Usage is bounded by your account's quota
(`quota_caps` on each session) rather than a hard count. **Expired sessions
do not count** toward usage: the idle reaper (§4) revokes them, so a session
you forgot to `delete()` frees its slot once it crosses the idle deadline.

### 3.4 Stream recovery & timeouts (push pairs with pull)

`run()` frames arrive over a realtime push channel. Push channels can fail
silently (a suspended background tab, a network blip) — and when they do,
**the run keeps executing and billing server-side** even though your app
sees zero frames. Never treat a silent stream as "the run failed": blindly
re-running a run that actually completed double-charges you.

Two read-only methods (SDK ≥ 0.18.0 / dispatcher ≥ 0.24.0) make recovery
deterministic:

```js
// 1. Did the run actually execute?
const st = await window.anna.agent.session.runStatus({
  app_session_uuid: sess.app_session_uuid,
  run_id: myRunId,
});
// st.status: "queued" | "running" | "completed" | "failed" | "cancelled"
// plus task_id, stream_id, started_at/finished_at, model, error

// 2. Recover its output without re-running (poll until done: true)
let after = 0;
for (;;) {
  const { frames, complete } = await window.anna.agent.session.frames({
    stream_id: st.stream_id, after_seq: after,
  });
  for (const f of frames) { handle(f.payload); after = f.seq; }
  if (frames.some((f) => f.done)) break;
  await new Promise((r) => setTimeout(r, 3000));
}
```

Wire methods: `agent.session.run.status` and `agent.session.frames`. Both
are read-only and consume no quota. Status is queryable for as long as a run
may last plus an hour (5 hours); frames are archived for 30 minutes, up to
20 000 per run — a replay window, not a limit on the run. `agent.session.frames` shares a
30/min/user rate limit with the host's own recovery machinery — back off on
`rate_limited`.

**The SDK already does the common case for you**: `sess.run()` arms a
first-frame fallback — if no frame arrives within `firstFrameTimeoutMs`
(default 20 s, pass it in the `run()` opts to tune) the stream transparently
self-recovers by polling `agent.session.frames` until `done`. Your
`for await` loop just sees slightly late frames.

Recommended client timeouts on top of that:

- **first frame ≥ 60 s** — queue wait alone can legitimately take up to
  120 s under load (the platform's own queue watchdog fires at 120 s and
  delivers a terminal `queue_timeout` frame);
- **inter-frame ≥ 120 s** — long tool calls produce no tokens while they
  run; keepalive frames cover most (not all) of these gaps.

And when a timeout DOES fire: check `runStatus` first, then either resume
via `frames` (status `completed`/`running`) or re-run (status
`failed`/`cancelled`) — never re-run blind.

### 3.5 How long a run may go on

A run is bounded by the user's quota, by `cancel`, and by these:

| Limit | Value | When it is reached |
|---|---|---|
| Wall clock | 4 hours | The run ends with an `error` frame, `code: "timeout"` |
| Steps (`recursion_limit`) | the user's own agent setting (200 by default); a larger value you pass is honored up to 10 000 | The run ends with `code: "recursion_limit"` |
| One custom-tool call | 240 seconds (120 seconds before host 1.1.0-beta.267) | The tool call fails; the run continues |
| One frame | 64 KiB — so custom-tool arguments are at most 48 KB | The call is rejected |
| A tool result | 50 000 characters | Truncated |
| Concurrent runs per user | 10 | Further runs wait in the queue; one that waits 120 seconds ends with `code: "queue_timeout"`. Before host 1.1.0-beta.276 a run that was under way could get that code by mistake, when 10 minutes passed without a tool call starting or ending |

A run that hits the wall clock or the step limit has not lost its work: the
session keeps everything up to that point. Start another run on the same
session ("continue") to carry on.

### 3.6 Follow runs your window did not start — `anna.agent.onRunFrame`

A run belongs to a session, not to a window. When one of your App's
**Executas** runs a session — a background task that keeps going while the
window is closed — your windows can follow it live (SDK ≥ 0.34.0):

```js
const off = window.anna.agent.onRunFrame(({ appSessionUuid, runId, streamId, seq, frame, done }) => {
  // `frame` has the same shape as the frames `sess.run()` iterates.
  if (frame?.event === "sse") render(appSessionUuid, frame.choices?.[0]?.delta);
  if (done) finished(appSessionUuid, runId);
});
// later: off();
```

- It delivers the frames of runs in **this App's sessions that no window
  started** — to every open window of the App, for the same user. Runs your
  window started with `sess.run()` keep arriving on their own stream and are
  not repeated here.
- **Expect a replay.** A window that opens in the middle of a run first
  receives the run's archived frames (up to 30 minutes back), in order, then
  the live ones. Build state from the frames; do not assume the first frame
  you see is the first of the run.
- **Frames are a live view, not a record.** Nothing is delivered while no
  window is open, and the archive is bounded. Keep the authoritative record
  where the run is driven — in the Executa — and use frames to draw what that
  record does not have yet. Fall back to asking the Executa when no frame has
  arrived for a few seconds.
- On a host page that predates it, `anna.agent.onRunFrame` is `undefined`.

### 3.7 Context usage — the `context` and `compacting` frames

The model's context lives on the platform: your App does not see how large
the model's window is, how much of it a call used, or when older steps were
summarized. After **every model call** of an agent run the host therefore
sends one `context` frame, on `sess.run()`'s stream and on `onRunFrame`
alike:

```json
{
  "event": "context",
  "call": 101,
  "model": "…",
  "window": 1048576,
  "usage":    { "input_tokens": 61240, "output_tokens": 1222, "cache_read_tokens": 3461, "cache_write_tokens": 0, "reasoning_tokens": 730, "credits": 71.4, "thinking_credits": 9.8 },
  "estimate": { "total": 62933, "system_prompt": 3400, "tools": 3633, "summary": 900, "history": 40000, "current_turn": 15000 },
  "budget":   { "output": 104857, "system_prompt": 52428, "tools": 104857, "current_turn": 104857, "keep": 209715, "compact_at": 786432 },
  "messages": { "stored": 200, "stored_tokens": 88000, "stored_limit": 2000, "sent": 84 },
  "summary": "reused",
  "totals":   { "calls": 101, "input_tokens": 5000000, "output_tokens": 200000, "cache_read_tokens": 349561, "cache_write_tokens": 6922, "credits": 5120.37 }
}
```

| Field | Meaning |
|---|---|
| `call` | Model calls so far in this run |
| `window` | The model's context window, in tokens (`null` when the model's configuration does not say) |
| `usage` | What the **provider** counted for this call. `input_tokens` is what the model actually read. `credits` is what the user was charged for the call, in the platform's credits — the summary written just before it (`summary: "created"`) included. `reasoning_tokens` is the part of `output_tokens` that was thinking, and `thinking_credits` the part of `credits` it took |
| `estimate` | The platform's own estimate of the request it sent, by part. Rough: use it for proportions, and `usage` for the total |
| `budget` | The platform's budgets, each a share of `window`. When `estimate.total` exceeds `compact_at` (75% of the window by default), the older history is summarized and about `keep` (20%) of the recent history is kept as it was. A model with a one-million-token window is compacted at about 786 000 tokens, one with 128 000 at 96 000 |
| `messages` | The session as stored (`stored`, `stored_tokens`; at most `stored_limit` messages are kept) and how many messages were sent |
| `summary` | `"created"`: older steps were summarized in this call. `"reused"`: an earlier summary stands in for them. `null`: nothing has been summarized |
| `summary_reason` | Only with `summary: "created"`. `"size"`: `estimate.total` passed `compact_at`. `"messages"`: the session held close to `stored_limit` messages |
| `totals` | Sums over the model calls of this run; `totals.credits` is what the run has cost so far |

Show the three sizes together — `window`, `usage.input_tokens` and
`budget.compact_at` — when you show any of them: they say how full the
window is and how far the run is from being compacted.

- `estimate`, `budget`, `messages` and `summary` are absent when the host
  could not compute them for a call; `usage` and `totals` are always there.
- A `usage.input_tokens` far below `estimate.total` means the provider did
  not read everything that was sent.
- `usage.cache_read_tokens` is what the provider served from its cache.
  Between two compactions the request only grows at its end, so on providers
  that cache automatically most of the input of every call after the first
  is read from cache.
- `credits` is the amount charged when the call ended. Where a provider
  reports its real cost afterwards the ledger is adjusted later, and that
  adjustment is not in any frame; a user who brings their own key is charged
  `0`. To show what one task cost, add up `usage.credits` over its calls —
  a task that spans several runs (a resumed one) is then counted whole.
  `credits` is new in host 1.1.0-beta.255 and absent before it.
- `thinking_credits` is there whenever `usage.credits` is, and `0` for a call
  that did not think. Add it up the way you add up `credits`; there is no
  total of it in `totals`. Do not work it out from `reasoning_tokens`: output
  tokens cost several times what input tokens do, so a call whose output was
  mostly thinking can still have spent most of its credits elsewhere. Both
  fields are new in host 1.1.0-beta.275.
- The frame is new in host 1.1.0-beta.254. Older hosts do not send it;
  treat frames with an `event` you do not know as ones to skip.
- Host 1.1.0-beta.255 renamed the budget fields: `history_limit` (a limit on
  the history alone, the same for every model) became `compact_at` (a limit
  on the whole request, a share of the window), `history_window` became
  `keep`, and `budget.summary` is gone. `summary_reason` is new.

Writing the summary is a model call of its own: seconds, sometimes tens of
seconds, in which the run produces nothing. Just before it starts the host
sends a `compacting` frame:

```json
{ "event": "compacting", "reason": "size" }
```

`reason` is `"size"` or `"messages"`, as in `summary_reason`. Show the user
that the earlier part of the conversation is being tidied up, and take the
note down when the next text or tool frame arrives. Nothing about it is
stored: it is not in the session's history, and a window that opens later is
not told. The frame is new in host 1.1.0-beta.255.


---

## 4. Cancellation & cleanup

| Action | Effect |
|---|---|
| `sess.cancel(runId)` | Aborts the in-flight turn; emits a final `complete` frame with `aborted: true` |
| `sess.delete()` | Revokes the `AnnaAppSession` row, frees the concurrency/quota slot. **Works even on an expired session** — release is identity-authed, not token-authed |
| `sess.refresh()` | Re-mints the token and slides the idle window (see §3.05) |
| Idle/hard expiry | A background reaper revokes expired sessions so they stop counting toward quota — you don't have to call `delete()` for *expired* ones |
| Window close | Host auto-revokes sessions belonging to that `window_uuid` after a short grace period |

`delete()` is **token-free**: you can always release a session by its
`app_session_uuid` even after its token expired. This fixes the previous
trap where an expired session could neither be used nor deleted and kept
occupying a quota slot.

After revocation, the row lingers briefly (default 24 h) so it stays
visible/auditable in `list({ include_expired: true })`, then the reaper
hard-deletes it and its conversation checkpoint.

Still, `delete()` sessions you're done with rather than waiting for the idle
timeout — it frees the slot immediately.

---

## 5. Token lifecycle (under the hood)

1. App calls `anna.agent.session(...)` → host mints an
   `app_session_token` (JWT, audience `aps-llm`, type
   `anna_app_session`, ~10 min TTL).
2. Token includes the `app_session_uuid` and the submode (plus the fixed client id).
3. `sess.run()` posts to `/api/v1/copilot/app/agent` with that token.
4. The **token TTL is decoupled from the session lifetime** (§3.0). The
   token is a short-lived *capability*; the `AnnaAppSession` row is the
   durable *identity*. The runtime re-mints the token on demand — on each
   `run()`, on `refresh()`, or automatically when resuming by uuid — so the
   short token TTL never limits how long your session can live (only the
   idle window + hard cap do).

You normally don't see the token at all — it lives in the runtime, keyed by
`app_session_uuid`. Persist the **uuid**, never the token.
For local dev see [local-dev-llm.md](local-dev-llm.md).

### 5.1 Error codes

| `error.name` | code | HTTP | Meaning / what to do |
|---|---|---|---|
| `APP_SESSION_EXPIRED` | `-32017` | 410 | Session crossed its idle or hard deadline. Create a new session. |
| `APP_SESSION_TOKEN_EXPIRED` | `-32018` | 401 | The capability token lapsed but the session is alive. Call `refresh()` (or just retry — `run`/`cancel`/`delete` self-heal the token). |
| `APP_SESSION_REVOKED` | `-32011` | 410 | Session was deleted/revoked. Create a new one. |
| `APP_TOOL_CALL_NOT_PENDING` | `-32021` | 409 | `tool_result` for a call that already ended (§3.07). Ignore it. The iframe SDK reports it as code `tool_call_not_pending`. |

Branch on `error.name` (the stable string), not the numeric code.

---

## 6. Quick reference

| Iframe call | Host endpoint |
|---|---|
| `anna.llm.complete(req)` | `POST /api/v1/copilot/app/complete` |
| `anna.llm.catalog({serviceType?})` | `/runtime/rpc` only (dispatcher `llm.catalog`, no standalone HTTP route) — see [App UI Media](/developers/apps/app-ui-media#discover-before-you-call) |
| `anna.agent.session({..., persistent?})` | `POST /api/v1/copilot/app/sessions` |
| `anna.agent.onRunFrame(fn)` | — (frames of Executa-started runs, pushed over the realtime channel) |
| `sess.run({content, maxTokens?, thinking?})` | `POST /api/v1/copilot/app/agent` (SSE) |
| `sess.cancel(runId)` | `POST /api/v1/copilot/app/agent/cancel` |
| `anna.agent.session.toolResult({...})` | `POST /api/v1/copilot/app/agent/tool_result` |
| `sess.refresh()` | `POST /api/v1/copilot/app/sessions/{uuid}/refresh` |
| `sess.delete()` | `DELETE /api/v1/copilot/app/sessions/{uuid}` |
| `anna.agent.list({...})` | `GET /api/v1/copilot/app/sessions` |

No manifest entry is required for any of these.

> The iframe SDK reaches all of these over its `postMessage` → `/runtime/rpc`
> relay, so the browser never holds an `app_session_token`. The HTTP routes
> above are what the SDK / `matrix` agent / standalone executas call directly.


---

## 7. Testing locally

- Vitest harness: `mountBundle({ manifest })` with `mocks: { "llm.complete": ... }` — see
  [tests/llm-complete-mock.test.ts](https://github.com/talentai/anna-app-cli/blob/main/tests/llm-complete-mock.test.ts).
- CLI: `anna-app dev --llm real|mock|off` — see
  [local-dev-llm.md](local-dev-llm.md).

---

## 8. Plugin parity (stdio Executa plugins)

Stdio Executa plugins reach the **same** `/copilot/app/*` surface as iframe apps,
but never hold a bearer themselves. Use the `executa_sdk` Python SDK:

```python
from executa_sdk import AgentSessionClient, SamplingClient

agent = AgentSessionClient(write_frame=write_frame)
sampling = SamplingClient(write_frame=write_frame)

# Wire your stdin loop — responses first, then live-frame notifications
def on_msg(msg: dict) -> bool:
    if "method" not in msg:
        return agent.dispatch_response(msg) or sampling.dispatch_response(msg)
    return agent.dispatch_notification(msg)   # live agent/session.frame

# Inside an `invoke`:
session = await agent.create(kind="agent", agent_submode="auto", label="my plugin")
async for frame in session.run("hello world"):   # yields each frame as it arrives
    if frame["event"] == "delta":
        ...
    elif frame["event"] == "final":
        result_text = frame.get("text", "")
await session.delete()

# Continue a session by uuid — for example one your page created:
session = await agent.attach(app_session_uuid)

# Plugin-side twin of agent.session.catalog():
catalog = await agent.catalog()
```

Or for L1 stateless completion:

```python
res = await agent.complete(messages=[
    {"role": "user", "content": {"type": "text", "text": "Say hi."}},
], max_tokens=64)
print(res["content"]["text"])
```

**Auth model**: the matrix host injects a per-invoke `sampling_token` into the
plugin's reverse-RPC `ctx`. The host's `ExecutaAgentHandler` uses it to mint
an `app_session_token` against `POST /copilot/app/sessions/from_sampling`,
caches the token internally keyed by `(user_id, plugin_name, app_session_uuid)`,
and **never** returns it to the plugin. All subsequent `agent/session.run|cancel|delete`
calls look the cached token up by `app_session_uuid`.

**Wire format**: `agent/session.run` delivers frames live. While the run is in
flight the host pushes each frame to the plugin as an `agent/session.frame`
notification (the SDK asks for it with `stream: true`), and the response still
carries the complete, authoritative `{run_id, stream_id, frames: [...], final}`.
The SDK yields the live frames as they arrive and fills in the rest from the
response, so your loop has the same structure as anna-app's
`agent.session().run()`. If the stdin loop is not wired as above, or either side
predates live frames, you get the response only — nothing breaks. See
[Streaming choice](/developers/tools/executa-agent#streaming-choice-live-frames-authoritative-response).

**Session ownership**: a session an Executa creates belongs to the App that
hosts the invoke; the Executa is recorded as its creator. When your page invokes
an Executa, the two share your App's sessions: `anna.agent.list()` includes the
sessions the Executa created, and the Executa can continue a page-created session
with `attach`. Those sessions resolve your App's `ui.host_api.agent.tools`
declaration (§1.1) — they no longer inherit the conversation's tools, so declare
what they need. See
[Session ownership](/developers/tools/executa-agent#session-ownership).

**Custom tools from an Executa**: an Executa gives its session tools the same
way a page does (§3.07) — `agent.create(tools=..., tool_handlers=...)` — and
the handlers run in the plugin process. The `tool_call` frame arrives as an
`agent/session.frame` notification and is answered with
`agent/session.tool_result`. Handlers belong to whoever starts the run: a
plugin continuing a session your page created passes its own with
`agent.attach(uuid, tool_handlers=...)`, and a page running a session the
plugin created needs its own `toolHandlers`. See
[Session tools](/developers/tools/executa-agent#session-tools).

**Manifest**: nothing to declare for access — every installed, enabled Executa
receives a `sampling_token` on each invoke. Live frames, `attach` and `catalog`
need Python `executa-sdk` 0.4.0; the host versions that introduce each
capability are listed under
[Local development](/developers/tools/executa-agent#local-development).

**Example**: [`anna-app-session-demo`](https://github.com/whtcjdtc2007/anna-executa-examples/tree/main/examples/anna-app-session-demo)
is the authoritative session example — one App that drives every session method
over both channels (the page's Host API and a bundled Executa's reverse RPC) and
continues the same session across them.

---

## 9. Related

- Design spec: `docs/design/app-llm-and-agent-access.md` (host-side details, security; plugin parity in §17).
- Auto-injected UI tools: [app-ui-llm.md](app-ui-llm.md).
- Manifest reference: [app-ui-manifest.md](app-ui-manifest.md).
