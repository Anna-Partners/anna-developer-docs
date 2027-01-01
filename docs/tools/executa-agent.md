---
title: "Agent Sessions — Multi-turn Tool-using Runs"
description: "Drive stateful, tool-using Anna Agent sessions from a stdio plugin via reverse JSON-RPC, with the same surface area as in-iframe anna-apps."
section: tools
slug: executa-agent
order: 10
updated: 2027-01-01
estimated_minutes: 11
---

Sampling ([previous chapter](/developers/tools/executa-sampling)) is **one request → one response**. Agent sessions extend that pattern to **persistent threads, host-executed tools, streaming frames, and cancellation** — the same things an iframe `anna-app` can already do today.

The goal is **plugin/app parity**: a Python plugin and a TypeScript anna-app should be drop-in interchangeable for the same agentic workload. Agent sessions ride the standard v2 handshake (`protocolVersion: "2.0"`) — there is no separate protocol version or capability to negotiate.

## Two API levels

| Level | Method                | Stateful? | Tool calls? | Use case                               |
|------:|-----------------------|:---------:|:-----------:|----------------------------------------|
|   L1  | `agent/complete`      |  no       |  no         | one-shot completion (sugar over sampling) |
|   L2  | `agent/session.*`     |  yes      |  yes        | multi-turn agent runs                  |

L1 is a convenience wrapper — if you only need single-turn text, prefer plain [sampling](/developers/tools/executa-sampling). L2 is what unlocks parity with anna-apps.

## Pre-conditions

End-to-end agent sessions need only **v2 negotiation** — the same handshake as sampling; see [Lifecycle](/developers/tools/executa-lifecycle#v2-capability-handshake). There is nothing to declare in the manifest and no user toggle: every installed, enabled Executa receives a `sampling_token` on each invoke, and that token is what unlocks both L1 (`agent/complete`) and L2 (`agent/session.*`). There are no per-invoke call or token caps; usage is billed to the user's CU balance.

## Auth chain (no bearer token in the plugin)

Just like sampling, every `invoke` carries a `sampling_token` in `params.context`. The host uses **that token** to mint an `app_session_token` against nexus's `POST /copilot/app/sessions/from_sampling` endpoint, then **caches the token in-process** keyed by `(user_id, plugin_name)`. The plugin only ever sees opaque `app_session_uuid`s.

```
plugin                     matrix host                       nexus
  │                             │                              │
  │── agent/session.create ────►│                              │
  │  (sampling_token in ctx)    │── POST /sessions/            │
  │                             │     from_sampling            │
  │                             │     Bearer = sampling_token  │
  │                             │◄── {app_session_uuid, token, │
  │                             │     thread_id, ...}          │
  │                             │   (host caches token)        │
  │◄── {app_session_uuid, ...} ─│   (token stripped from result)│
```

This is **symmetric to sampling** — the plugin is never trusted with a long-TTL credential. The cache is bounded (LRU, ~4096 entries) and an `agent/session.delete` immediately evicts the entry.

## Reverse RPC methods

| Method                  | Purpose                                              |
|-------------------------|------------------------------------------------------|
| `agent/session.create`  | Mint an app session, return `{app_session_uuid, thread_id, agent_submode, granted_tools}` (`granted_tools` = the session's effective tool set) |
| `agent/session.run`     | Send a user message; frames arrive live while the run is in flight, and the response carries the whole turn as `frames[]` (see *Streaming choice* below) |
| `agent/session.cancel`  | Abort an in-flight `run_id`                         |
| `agent/session.history` | Read the persisted transcript: `{messages, next_cursor, _meta}` (`limit` 1–200, opaque `cursor`) |
| `agent/session.delete`  | Idempotent teardown; evicts the cached token        |
| `agent/session.list`    | List the user's live sessions this Executa can reach: `{sessions: [...]}` (see *Session ownership* below) |
| `agent/session.refresh` | Re-mint the session token by `app_session_uuid` and slide its idle window; also the first call when you pick up a session you did not create |
| `agent/session.run.status` | Point-in-time status of one `run_id` (`queued` / `running` / `completed` / `failed` / `cancelled`) plus its archived `stream_id` |
| `agent/session.frames`  | Replay a run's archived stream by `seq`: `{frames: [{seq, payload, done}], complete}` |
| `agent/session.catalog` | Which platform tools a session created right now would resolve: `{platform_tools, manifest_declared, declared_wildcard, inherit_host_tools?}`. No params; mints no session, consumes no quota |
| `agent/session.tool_result` | Answer a `tool_call` frame of a session created with `tools`: `{accepted, truncated}` (see *Session tools* below) |
| `agent/complete`        | Single-turn completion (L1)                         |

The host also sends one **notification** in the other direction — `agent/session.frame`, a live frame of an in-flight `run`. It has no `id` and expects no reply.

### `agent/session.create` params

| Field             | Required | Notes                                                                  |
|-------------------|:--------:|-----------------------------------------------------------------------|
| `kind`            | yes      | `"agent"` (multi-turn agent) or `"fixed"` (single-tool agent)         |
| `agent_submode`   | for `kind=agent`  | `"auto"` (LLM picks tools) only in v2.1                  |
| `fixed_client_id` | for `kind=fixed`  | Tool's `client_id` to single-call against                |
| `label`           | no       | Free-text trace label                                                 |
| `tools`           | no       | Tools that exist only in this session and are executed by your plugin: `[{name, description, inputSchema}]` (see *Session tools* below) |
| `persistent`      | no       | `true` for a session that expires after 30 days without use and has no 24-hour cap (the default is 30 minutes idle, 24 hours at most). `kind=agent` only. See [Long-running work](#long-running-work) |

**Where the tools of the session run.** An `auto` session that can act on the user's machine — it inherits the conversation's tools, or has a tool such as `fs_*` or `exec_run` — runs those tools on the Agent your Executa runs on, also when the user's default Agent is another one, and stays there when the default changes (host **1.1.0-beta.277** or later). This holds for sessions created from an App's tool call or from background work; a session created during a conversation follows the conversation's Agent. Session tools always run in your process.

### `agent/session.run` params

| Field               | Required | Notes                                                                |
|---------------------|:--------:|----------------------------------------------------------------------|
| `app_session_uuid`  | yes      | The session to run in                                                |
| `content`           | yes      | The user message of this turn                                        |
| `attachments`       | no       | Images for a vision model: `{ "type": "image/png", "data": "<base64>" }` or `{ "type", "url" }` |
| `systemPrompt`      | no       | System prompt for this run only                                      |
| `modelPreferences`  | no       | `{ "hints": [{ "name": "<model>" }] }` — the model for this run; the user's main model otherwise. A full model name selects exactly that model, a part of one the first that contains it — see [Model selection](/developers/tools/executa-sampling#model-selection-precedence) |
| `thinking`          | no       | How much the model thinks before it answers: `true` / `false`, or `{ "enabled": bool, "effort": "minimal" \| "low" \| "medium" \| "high" \| "xhigh" \| "max", "budgetTokens": int }`. Absent: the model's own default. The platform maps it to the model and reports what it applied in the `run_meta` frame's `thinking` — a setting the model cannot follow is ignored, never an error. Same field as on [`sess.run`](/developers/apps/llm-and-agent#32b-thinking-models-thinking). Needs SDK ≥ 0.5.0 and Agent ≥ 1.1.0-beta.62; an older Agent drops it |
| `allowed_tools`     | no       | Narrow the session's tools by name for this turn                     |
| `recursion_limit`   | no       | Steps the run may take (see [Long-running work](#long-running-work)) |
| `run_id`            | no       | Your own id for the run; generated otherwise                         |
| `stream`            | no       | `true` to also receive each frame live (see *Streaming choice* below) |

The SDKs take the same options in their own spelling (`system_prompt=`, `model_preferences=`, `thinking=` in Python; `systemPrompt`, `modelPreferences`, `thinking` in Node.js; `SystemPrompt`, `ModelPreferences`, `Thinking` in Go).

### Frame shapes (from `agent/session.run`)

`agent/session.run` answers with `{run_id, stream_id, frames, final, frame_count}`. Every frame carries `seq` (0-based, in order) and `stream_id`:

```json
{ "event": "started" }
{ "event": "run_meta", "run_id": "...", "granted_tools": ["..."], "model": "..." }
{ "event": "delta",    "text": "...", "raw": { "choices": [ ... ] } }
{ "event": "complete", "task_complete": { "status": "completed" }, "raw": { ... } }
{ "event": "final",    "text": "<full assistant text>", "synthesized": true }
```

- **`delta`** — one streamed text chunk. The host normalizes the upstream OpenAI-style chunk for you; the original is kept under `raw`.
- **`complete`** — end of the turn (`task_complete` carries status and token usage).
- **`final`** — appended by the host: the concatenation of every `delta`. Also returned as the top-level `final`, so "give me the reply" is `result["final"]["text"]`.
- **`raw`** — any other upstream chunk, passed through under `raw` so it is never mistaken for text. Two kinds are worth reading when a run would otherwise look stuck, because a model thinks, and writes the arguments of a tool call, before any of it becomes a `delta` or a `tool_call` — minutes, for a long thought or a whole file. `raw.choices[0].delta` then carries `thinking_meta` / `thinking` (a piece of the thought; `thinking_done` ends it), or `tool_calls: [{ index, function: { name, arguments } }]` — the first chunk of a call has its `name`, the rest add to `arguments`.
- **`tool_call`** — the model called one of the session's own tools and the call is waiting for your plugin's answer (see *Session tools* below).
- **`context`** — sent after every model call: the model's window, the tokens the provider counted and the credits the call was charged, the platform's budgets (shares of the window) and whether older steps were just summarized. Fields: [Context usage](/developers/apps/llm-and-agent#37-context-usage-the-context-and-compacting-frames).
- **`compacting`** — sent just before the platform summarizes the older part of the context (`reason`: `size` or `messages`). The summary is a model call of its own, so the run is silent for a while after it; nothing about it is stored.
- Status frames (`queued`, `started`, `run_meta`, `error`) pass through unchanged; `keepalive` is dropped. Skip frames whose `event` you do not know: new ones are added.
- **A run that fails names its reason once.** The reason arrives either as an `error` frame (`{"event": "error", "code": "...", "message": "..."}`) or, when the worker itself reports it, as a chunk passed through as it is: `{"event": "sse", "error": "<text>", "error_type": "<code>"}` — `quota_exhausted`, `context_overflow`, `recursion_limit`, `provider_rate_limited` and the like. The stream of a failed run then closes with `{"event_type": "stream_end", "reason": "task_failed", "error": "<the same text>"}`, which has no `event` and **no code**. Decide what to do next from the frame that carries the code, and do not let the closing frame replace it: a plugin that keeps "the last frame with an `error`" sees `quota_exhausted` as an unknown error and retries a run that cannot succeed until the user has credits again.

## Streaming choice — live frames, authoritative response

`agent/session.run` hands you a turn twice, over the same stdio pipe:

1. **Live.** While the run is in flight, the host pushes each frame to the plugin as an `agent/session.frame` notification as soon as it arrives from upstream. You opt in per request with `stream: true`, and you must send your own `run_id` with it — `run_id` is the only key that ties a notification to its run before the response exists. The Python SDK does both for you.
2. **Complete.** When the turn ends, the JSON-RPC response carries every frame as `frames[]`, in the shape described above.

**The response stays authoritative.** Live frames are the same frames delivered early, never a second stream: `seq` in a notification always equals the frame's index in the response `frames`, and `frame` is identical to `frames[seq]`. Whatever did not reach the plugin live is in the response, so correctness never depends on the live path.

The notification travels host → plugin and has no `id`:

```json
{"jsonrpc":"2.0","method":"agent/session.frame",
 "params":{"run_id":"run_3f9a1c0b7d2e4a55","seq":1,
           "frame":{"event":"delta","text":"Got ","raw":{"choices":[{"delta":{"content":"Got "},"index":0}],"event":"sse"},
                    "seq":1,"stream_id":"strm_8c1d0e2f4a6b7c90"}}}
```

- **`run_id`** — correlates the notification with its run; it is also the key for `agent/session.cancel`.
- **`seq`** — starts at 0; equals `frame.seq` and the frame's index in the response `frames`.
- **`frame`** — a normalized frame, exactly as listed under *Frame shapes*.

Every live notification of a run is written before that run's response. The synthesized `final` frame only exists once the turn closes, so it is never pushed live — it arrives with the response.

### Wire the notification into your stdin loop

The SDK can only yield live frames if your stdin loop hands it the notifications. That is one extra branch next to the response routing you already have:

```python
def handle_message(msg: dict) -> None:
    if "method" not in msg:                    # reply to one of your reverse RPCs
        if not agent.dispatch_response(msg):
            sampling.dispatch_response(msg)
        return
    if agent.dispatch_notification(msg):       # live agent/session.frame
        return
    ...                                        # initialize / describe / invoke / ...
```

`dispatch_notification` returns `True` when it consumed the message and is safe to call from any thread. Business code does not change: `async for frame in session.run(...)` now yields each frame as it arrives and, once the response lands, yields whatever was not delivered live. Frames always come out in `seq` order, without gaps or duplicates — even when your loop handles stdin lines on a thread pool and two notifications overtake each other.

### Fallbacks

There is no capability to negotiate and the protocol version stays `"2.0"`: the plugin asks per request, and a side that does not know about live frames simply behaves as before. Every combination is correct, so the SDK, your plugin, and the host can be upgraded in any order.

| Plugin side | Host side | What you get |
|-------------|-----------|--------------|
| SDK with live frames, stdin loop wired | Host with live frames | Live frames, then the complete response |
| SDK with live frames, stdin loop **not** wired | Host with live frames | Your loop drops the notifications → response only (buffered). Holds for runs of up to 4096 frames — a longer run needs the loop wired, see [Limits and recovery](#limits-and-recovery) |
| SDK with live frames | Older host (ignores `stream`) | Response only (buffered) |
| Older SDK (never sends `stream`) | Host with live frames | The host pushes nothing → response only (buffered) |

Three more behaviors to design for:

- **A slow plugin loses live delivery, not frames.** The host never blocks on a live frame. The first time one cannot be written — more than 1 MiB is already queued on the plugin's stdin, or stdin is closed — the host stops pushing for that run, with no retry and no catch-up. What was pushed is always a contiguous prefix `seq = 0..k`; the rest arrives with the response. This holds while the run fits in a response; past 4096 frames there is no response copy to fall back on, and a frame that cannot be pushed fails the run (see [Limits and recovery](#limits-and-recovery)).
- **Leaving the loop early cancels the run.** If you `break` out of `async for` before the turn ends, the SDK sends a best-effort `agent/session.cancel` for that `run_id`, so the upstream run stops spending quota.
- **A failed run can still have delivered frames.** The response is the usual error and frames that were already pushed are not retracted: business code may see a few frames and then an `AgentError`.

### Limits and recovery

**A response carries at most 4096 frames; a run can be longer.** Every text chunk, reasoning chunk and tool-argument chunk the model streams is one frame (keepalives are not counted), so a long report crosses this line routinely.

- **Up to 4096 frames** — everything above applies: the response carries every frame and is authoritative.
- **More than 4096 frames** — the host drops the copy it kept for the response the moment the run grows past the line, and delivers the run through `agent/session.frame` notifications only. The response comes back with `frames: []`, `frames_omitted: true`, `frame_count` (every frame of the run) and the usual `final` with the full text; the synthesized `final` frame also arrives live, as the run's last frame. Iterating `session.run(...)` yields the same sequence as for a short run.

A long run therefore depends on live delivery:

- Send `stream: true` (the SDKs always do) and [wire the notification into your stdin loop](#wire-the-notification-into-your-stdin-loop). If a frame past the line cannot be pushed — live frames are off, or your plugin fell more than 1 MiB behind reading stdin — the host aborts the run with `-32046`, cancels it upstream, and says why: `agent run produced more than 4096 frames and the rest could not be delivered live: send stream: true and keep reading agent/session.frame notifications`.
- The host cannot tell a plugin that reads its notifications from one that drops them. With `stream: true` but an unwired loop, a long run "succeeds" with an empty `frames`: the SDK yields the `final` frame only and logs a warning. Earlier SDK releases yield nothing.
- Without an SDK, take the text from the response's `final` (or from the live frames) — do not rely on `frames`.

Hosts that predate this rule abort every run at 4096 frames with `agent run exceeded 4096 frames`.

A `run` call has no time budget of its own (see [Long-running work](#long-running-work)). If its response is lost, do not blindly re-run: ask `agent/session.run.status` whether the run completed (and was charged), then page its output with `agent/session.frames` using the `stream_id` that `run.status` returns. `frames` replays the **archived** stream, so each `payload` is the un-normalized upstream frame (`{"event": "sse", "choices": [...]}` for text), the same shape an iframe app sees.

## Session tools

A session's agent normally works with platform tools: they run on the platform or on the user's Anna Agent. A **session tool** runs in **your plugin process**. You describe it when you create the session, the model decides when to call it, and the SDK runs your handler and hands the result back. The host continues **the same run** — there is no tool loop in your code.

This is the reverse-RPC twin of [custom tools for an App page](/developers/apps/llm-and-agent#307-custom-tools-your-apps-own-functions-as-tools): the same definitions, the same `tool_call` frame, the same result method. Only the place where the handler runs differs.

```python
session = await agent.create(
    tools=[
        {
            "name": "replace_text",
            "description": "Replace every occurrence of an exact substring in the document.",
            "inputSchema": {
                "type": "object",
                "properties": {"find": {"type": "string"}, "replace": {"type": "string"}},
                "required": ["find", "replace"],
                "additionalProperties": False,
            },
        }
    ],
    tool_handlers={
        "replace_text": lambda args, call: f"Replaced {doc.replace_all(args['find'], args['replace'])} occurrence(s).",
    },
)

async for frame in session.run("Fix the typos."):
    ...   # tokens and progress frames, as with any agent session
```

- **`tools`** is plain JSON and travels with `agent/session.create`. It is what the model sees: `name`, `description` and an `inputSchema` (JSON Schema, top-level `type: "object"`; omit it for a tool with no arguments). The rules and limits are those of the App page — see the [limits table](/developers/apps/llm-and-agent#307-custom-tools-your-apps-own-functions-as-tools).
- **`tool_handlers`** stays in your process. `handler(arguments, call)` may be a plain function (the SDK runs it on a worker thread) or `async`; `call` carries `call_id`, `name` and `run_id`.

Session tools need no manifest entry and no user consent: the handler runs in an installed, enabled plugin that could already do the same thing on its own. Neither the Anna Agent nor the platform executes them — they forward the call and the result. `granted_tools` lists your tool names after the platform tools, or after `"*"` for a session that inherits the conversation's tool kit.

### On the wire

`tools` is forwarded with `agent/session.create`. When the model calls one, the run's frame stream carries one more frame, pushed live like any other:

```json
{"jsonrpc":"2.0","method":"agent/session.frame",
 "params":{"run_id":"run_3f9a1c0b7d2e4a55","seq":7,
           "frame":{"event":"tool_call","call_id":"0193a5c2-7d1e-7c44-9b0a-2f6d1e8a4b77","name":"replace_text",
                    "arguments":{"find":"teh","replace":"the"},"timeout_ms":240000,
                    "seq":7,"stream_id":"strm_8c1d0e2f4a6b7c90"}}}
```

Your plugin answers it with a reverse RPC of its own — while `agent/session.run` is still in flight:

```json
{"jsonrpc":"2.0","id":"7f3c","method":"agent/session.tool_result",
 "params":{"app_session_uuid":"aps_4d2a9c81e0f3","call_id":"0193a5c2-7d1e-7c44-9b0a-2f6d1e8a4b77",
           "content":"Replaced 2 occurrence(s).","context":{"invoke_id":"inv_91be"}}}
```

```json
{"jsonrpc":"2.0","id":"7f3c","result":{"accepted":true,"truncated":false}}
```

| Field | Notes |
|-------|-------|
| `app_session_uuid`, `call_id` | required |
| `content` | what the model reads; the error message when `is_error` is true. Longer than 50 000 characters is truncated (`truncated: true`), not rejected |
| `attachments` | optional images for a vision model, same shape as `run`'s `attachments`: `{ "type": "image/png", "data": "<base64>" }` or `{ "type", "url" }` |
| `is_error` | optional; `true` reports the call as failed — the model can correct itself and retry |

The tool's start and end still arrive as `raw` frames (`raw.choices[0].delta.tool_start` / `tool_end`); their `id` equals the `call_id`.

### What a handler may return

| Handler does | The model receives |
|--------------|--------------------|
| returns a string | that text |
| returns `{"content": ..., "attachments": [...]}` | the text, plus the images as visual input |
| returns `None` | an empty result |
| returns any other value | its JSON |
| raises, or the tool has no handler | the error message, as a failed call |

### How a call ends

| Situation | The model sees | Your run sees |
|-----------|----------------|---------------|
| handler returns | the result | `tool_end` |
| handler raises | the error message | `tool_end` with `is_error: true` |
| arguments do not match `inputSchema` | the validation error — **your handler is not called** | `tool_end` with `is_error: true`, no `tool_call` frame |
| nothing answers within `timeout_ms` (240 s) | `tool '<name>' timed out…` | `tool_end` with `is_error: true` |
| the `tool_call` frame could not be pushed live | `tool call was not delivered to the plugin…` | `tool_end` with `is_error: true` |
| `agent/session.cancel` / `agent/session.delete` | — (the run stops) | the run ends as cancelled |

A call always ends, and the run goes on.

### Things to know

- **Handlers run when the frame arrives**, once per `call_id`, whether or not your code iterates the run, and regardless of `seq` order. The model may issue several calls at once — they run concurrently, so make handlers safe for that.
- **The stdin loop must route notifications.** A handler is started by `agent.dispatch_notification(msg)` ([wiring](#wire-the-notification-into-your-stdin-loop)). If notifications never reach it, no handler runs, every call ends by timeout, and the SDK logs a warning when the run returns.
- **Live frames are required.** A `tool_call` frame is only useful while the run is in flight — by the time the response arrives, the run is over. The SDKs always send `stream: true`. When the Anna Agent knows a `tool_call` frame did not go out live — the request had no `stream: true`, or live push already stopped for this run because the plugin fell behind — it answers that call itself with a fixed error, so the call ends at once instead of waiting out the timeout. Frames in the response's `frames[]` never start a handler.
- **Handlers run in the invoke that started the run.** The tool result — and any reverse RPC the handler makes through an SDK client — carries that invoke's `context.invoke_id`, even though the frame arrived on your stdin reader. In Go, which has no implicit context, the run remembers the id set with `SetInvokeID` when it started.
- **Handlers belong to whoever starts the run.** The definitions are stored with the session; `tool_call` frames go only to the run that triggered them:

  | Who starts the run | Who receives `tool_call` |
  |--------------------|--------------------------|
  | The plugin that created the session | That plugin |
  | The same plugin in a later invoke, or after a restart | It again — bring handlers with `attach(uuid, tool_handlers=...)` |
  | The App's page, on a session your plugin created | The page — it needs its own `toolHandlers` |
  | Your plugin, on a session the page created | Your plugin — `attach(uuid, tool_handlers=...)` |

  The first answer wins; anyone who can reach the session may give it.
- **The tool set is fixed when the session is created.** `run`'s `allowed_tools` can narrow it by name for one turn.
- **Without `tool_handlers`**, handle `tool_call` frames yourself and call `session.tool_result(call_id, content, attachments=..., is_error=...)`. Answering a call that already ended fails with `-32049` — ignore it.
- **In the conversation, your tools join the conversation's tool kit.** A session your Executa creates in the conversation inherits the conversation's tools (see [Tool surface follows the hosting App](#tool-surface-follows-the-hosting-app)); your session tools are added to them. A session tool whose name is already used there fails the run before the model is called, with an `error` frame whose `code` is `custom_tool_name_conflict`; it never shadows the conversation's tool. Prefix your names (`notes_read`, not `read`) — the conversation's tool kit can grow. From host 1.1.0-beta.276 that tool kit no longer has `spawn_subagent`, `launch_async_agent`, `list_agents`, `check_agent`, `correct_agent`, `cancel_agent` or `confirm_agent_result`: drop them from your system prompts.
- **An older Anna Agent drops `tools` silently.** The SDK detects that (`granted_tools` lacks your tool names), deletes the session and raises an error with code `-32008` — it never leaves you with a tool-less agent that makes results up.
- **Handler time counts against the run's wall clock** (4 hours), and each call has its own 240 seconds (120 seconds before host 1.1.0-beta.267). A handler that needs longer should start the work, return at once, and let the model ask for the result with another tool.

## Long-running work

An agent run started by an Executa may take hours and call tools hundreds of times. Nothing in the path cuts it short on a timer of its own:

| | Value | What happens there |
|---|---|---|
| Run wall clock | 4 hours | The run ends with an `error` frame, `code: "timeout"` |
| Steps (`recursion_limit`) | the user's own agent setting (200 by default) unless you pass a larger one; at most 10 000 | The run ends with `code: "recursion_limit"` |
| Silence between host and platform | 60 seconds without a byte (the platform sends a keepalive every 15) | `-32046`, `no data from Nexus for 60s; the run was cancelled upstream` |
| First byte | 180 seconds — a sleeping Cloud Agent may have to be woken first | the same |
| `run()` in the SDKs | no limit by default (`timeout=None`); pass one if you want it | — |
| One session-tool call | 240 seconds (120 seconds before host 1.1.0-beta.267) | The call fails, the run continues |
| Frames in the response | 4096 | Longer runs are delivered live only — see [Limits and recovery](#limits-and-recovery) |

What makes that work, and what your plugin has to do:

- **The session token renews itself.** The host mints a short-lived token for the session and, when it has expired, gets a new one with the `sampling_token` of the context the call came from. `run`, `tool_result`, `cancel`, `history` and `delete` all do this, so a tool result two hours into a run is accepted like the first one. For a session your Executa may access, `run` no longer needs `attach()` first.
- **Keep your stdin loop reading.** A long run is a long stream of `agent/session.frame` notifications and `tool_call`s. Route them to the SDK and do the slow work elsewhere — a loop that stops reading loses live delivery, and past 4096 frames that fails the run.
- **Use a persistent session for work that continues later.** `create(persistent=True)` (Python; `persistent: true` in Node.js, `Persistent: true` in Go). A host that predates the option would create an ordinary session, so the SDKs check the reply, delete that session and raise `-32008` instead.
- **The context is managed for you, inside a run too.** The context is append-only — what was sent is sent again unchanged, so the provider's automatic prompt caching hits on the prefix. When the request approaches the model's context window (75% of it by default), its older steps are summarized and the user message that started the run is kept as written. A `compacting` frame announces the summary, and a `context` frame after each model call tells you how large the context is and when that happened; a plugin that drives long work can record them and show them to the user.
- **Plan for the run ending early.** A deployment, a network drop or the wall clock can end a run that was doing fine. The session keeps everything up to that point — including a tool call that was cut off, which is repaired before the next model call — so the recovery is another `run` on the same session saying "continue". Cancel the old run and confirm it is over with `agent/session.run.status` before starting the new one, and stop after a few attempts that made no progress.
- **Work that outlives the invoke.** A run started from a background task keeps going after the `invoke` that started it has returned; the host serves its reverse RPCs with the Executa's [background credentials](/developers/tools/executa-lifecycle#background-execution). While runs are in flight, a Cloud Agent is not suspended — for up to 24 hours after a window of the App last called the Executa.
- **The App's windows can watch.** Frames of a run no window started are pushed to every open window of the hosting App: [`anna.agent.onRunFrame`](/developers/apps/llm-and-agent#36-follow-runs-your-window-did-not-start-annaagentonrunframe). They are a live view, not a record — keep the record in your plugin.

### Node.js and Go

The same thing in the other two SDKs. Node.js mirrors the page SDK — `toolHandlers`, and `handler(args, { callId, name, runId })`:

```js
const { AgentSessionClient, bindInvoke } = require("@anna/executa-sdk");

const agent = new AgentSessionClient();

// stdin loop: responses, then notifications (live frames start the handlers)
function onMessage(msg) {
  if (!("method" in msg)) return agent.dispatchResponse(msg);
  if (agent.dispatchNotification(msg)) return true;
  return false;   // initialize / describe / invoke / ...
}

// inside an invoke
async function fixTypos(params, doc) {
  return bindInvoke(params, async () => {
    const session = await agent.create({
      tools: [{
        name: "replace_text",
        description: "Replace every occurrence of an exact substring in the document.",
        inputSchema: {
          type: "object",
          properties: { find: { type: "string" }, replace: { type: "string" } },
          required: ["find", "replace"],
          additionalProperties: false,
        },
      }],
      toolHandlers: {
        replace_text: ({ find, replace }) => `Replaced ${doc.replaceAll(find, replace)} occurrence(s).`,
      },
    });
    let reply = "";
    for await (const frame of session.run({ content: "Fix the typos." })) {
      if (frame.event === "delta") reply += frame.text;
    }
    await session.delete();
    return reply;
  });
}
```

In Go a handler returns `(any, error)`: a string, an `agent.ToolResult{Content, Attachments}`, any JSON-serializable value, or an error to fail the call. `Run` blocks until the turn ends, so the stdin loop has to keep reading on another goroutine — a handler's result is answered through it:

```go
import (
	"context"
	"fmt"

	"github.com/anna-executa/sdk/go/agent"
)

var client = agent.New(nil)

// stdin loop, for every line:
//   if client.DispatchResponse(raw) || client.DispatchNotification(raw) { continue }

func fixTypos(ctx context.Context, invokeID string, doc *Document) (string, error) {
	client.SetInvokeID(invokeID)
	session, err := client.Create(agent.CreateOptions{
		Tools: []map[string]any{{
			"name":        "replace_text",
			"description": "Replace every occurrence of an exact substring in the document.",
			"inputSchema": map[string]any{
				"type": "object",
				"properties": map[string]any{
					"find":    map[string]any{"type": "string"},
					"replace": map[string]any{"type": "string"},
				},
				"required":             []string{"find", "replace"},
				"additionalProperties": false,
			},
		}},
		ToolHandlers: map[string]agent.ToolHandler{
			"replace_text": func(ctx context.Context, args map[string]any, call agent.ToolCall) (any, error) {
				find, _ := args["find"].(string)
				replace, _ := args["replace"].(string)
				n, err := doc.ReplaceAll(find, replace)
				if err != nil {
					return nil, err // reported to the model as the tool's failure
				}
				return fmt.Sprintf("Replaced %d occurrence(s).", n), nil
			},
		},
	})
	if err != nil {
		return "", err
	}
	defer session.Delete()

	result, err := session.Run(ctx, agent.RunOptions{Content: "Fix the typos."})
	if err != nil {
		return "", err
	}
	text, _ := result.Final["text"].(string)
	return text, nil
}
```

**Example**: [`anna-app-session-tools-demo`](https://github.com/whtcjdtc2007/anna-executa-examples/tree/main/examples/anna-app-session-tools-demo) runs the same three tools in the page or in its bundled Executa (`executas/session-tools-python`), switchable in the UI.

## Session ownership

**A session belongs to the App that hosts the invoke.** The Executa that calls `agent/session.create` is recorded as the session's *creator*, not as its owner. The platform records the hosting App in the per-invoke `sampling_token`; a plugin cannot choose or override it.

| Where the invoke comes from | The session belongs to |
|-----------------------------|------------------------|
| An App window calling `tools.invoke`, or an async tool job | That App |
| The agent of an agent session calling your tool during a run | Whatever hosts that session |
| The agent calling your tool in the conversation | The conversation |

Sessions that an App's page creates with `anna.agent.session(...)` are unaffected — they belong to that App, as before.

### Tool surface follows the hosting App

| The invoke is hosted by | Tools a session created by your Executa resolves |
|-------------------------|--------------------------------------------------|
| An App | Exactly what a session created by that App's page resolves: server-side tools, plus the host-kit tools the **App** declares in `ui.host_api.agent.tools`. Nothing is inherited from the conversation. See [Tool surface — declaration is consent](/developers/apps/llm-and-agent#11-tool-surface-declaration-is-consent). |
| The conversation | The Executa's own `agent_tools` declaration plus, by default, the conversation's tool kit (`granted_tools` starts with `"*"`). |

`agent/session.catalog` answers "what would a session created right now resolve?" for the invoke you are in. Inside an App it reports that App's declaration — a host-kit tool the App did not declare shows `blocked_by: "manifest"`. In the conversation it adds `inherit_host_tools: true`, meaning sessions also get the conversation's tool kit, which the catalog does not enumerate.

### Who can reach a session

- **Inside an App, sessions are shared** between the App's page and every Executa the App invokes. The page's `anna.agent.list()` includes sessions your Executa created, `agent/session.list` returns every live session of that App, and either side can continue a session the other one started. There is no per-creator isolation inside an App: invoking an Executa entrusts it with that App's sessions.
- **In the conversation, each Executa sees only the sessions it created there.** Executas that happen to be called from the same conversation cannot list or reach each other's sessions.
- **Sessions never leave the App that hosts them.** An invoke hosted by one App cannot reach another App's sessions or sessions created in the conversation, and an invoke from the conversation cannot reach an App's sessions — not even sessions the same Executa created there.

A session outside your reach is reported as *not found*; the platform does not reveal whether it exists. Storage scopes are separate and unchanged — see [Persistent Storage](/developers/tools/executa-storage).

To continue a session you did not create — for example one the App's page created — call `agent/session.refresh` with its uuid first. The Anna Agent then holds a token for it, and `run` / `cancel` / `history` / `delete` work as usual. The Python SDK wraps this as `attach`:

```python
session = await agent.attach(app_session_uuid)   # refresh first, then a usable handle
async for frame in session.run("Continue from the page's last message."):
    ...
```

`refresh` does not report the tool surface, so do not rely on `granted_tools` of an attached handle — read the `run_meta` frame of a run instead.

### Migration: declare the tools your sessions need

One behavior changes for existing code: **inside an App, a session created by a bundled Executa no longer inherits the conversation's tools.** It used to get the conversation's full tool kit by default — a wider surface than the App itself was granted. It now resolves the App's declaration, like any other session of that App. The change arrives with the Anna server release that introduces session ownership; there is no flag to opt in or out.

If your App relied on inheritance, declare the tools in the App manifest:

```json
{
  "ui": {
    "host_api": {
      "agent": { "tools": ["fs_read_file", "exec_run"] }
    }
  }
}
```

Use `"tools": ["*"]` for every host-kit tool. The signal that you are affected is in the `warnings` array of the `run_meta` frame:

| `code` | Meaning |
|--------|---------|
| `INHERIT_IGNORED` | The session was created with an explicit `quota_caps.inherit_host_tools: true`, which is ignored for a session hosted by an App. |
| `NO_TOOLS_AVAILABLE` | The run resolved zero tools. Whatever side effects the model claims did not happen. |

Sessions created in the conversation behave as before. Sessions that an Executa created inside an App *before* the change are not recorded as belonging to that App, so they can no longer be reached from it — create a new session (agent sessions expire after 30 minutes of inactivity in any case).

## Local development

Each capability starts at these versions. On anything older, live frames fall back to the buffered response (see *Fallbacks*) and `agent/session.catalog` is rejected as an unknown method (`-32601`).

| Capability | Production | `anna-app dev` | `executa-sdk` |
|------------|------------|----------------|---------------|
| Live frames (`stream: true` → `agent/session.frame`) | The next Anna Agent release | CLI **0.1.68** (local runtime `0.2.0a39`) | Python **0.4.0** |
| `agent/session.catalog` | The next Anna Agent release, together with the next Anna server release | CLI **0.1.68** (local runtime `0.2.0a39`) | Python **0.4.0** — `catalog()` |
| `attach()` | Already available — it calls `agent/session.refresh` | CLI **0.1.68** (local runtime `0.2.0a39`) | Python **0.4.0** |
| Session ownership | The next Anna server release | CLI **0.1.68** — the page and its bundled Executas run as one dev App and share its sessions | — |
| Session tools (`tools`, `tool_call`, `agent/session.tool_result`) | Anna server **1.1.0-beta.252** together with the next Anna Agent release | CLI **0.1.74** (local runtime `0.2.0a44`) | Python **0.5.0**, Node.js **0.3.0**, Go `agent` package |
| Runs of more than 4096 frames (`frames_omitted`) | The next Anna Agent release | CLI **0.1.74** | Any version with live frames; Python **0.5.0**, Node.js **0.3.0** and the Go `agent` package also recover `final` for an unwired plugin |
| Long runs (no time budget, token renewal), `persistent` | Anna server **1.1.0-beta.254** together with Anna Agent **1.1.0-beta.62** | CLI **0.1.75** (local runtime `0.2.0a45`) | Python **0.5.0**, Node.js **0.3.0**, Go `agent` package |

Notes for the local tools:

- Sessions minted by `anna-app dev` are dev sessions: their tools are not derived from your manifest declaration. Check the [migration](#migration-declare-the-tools-your-sessions-need) against the platform, not the harness. For the same reason a dev session never inherits the conversation's tool kit — the name-conflict rule for session tools can only be observed on the platform.
- `anna-app executa dev` runs a single Executa without an App. From CLI **0.1.68** it pushes live frames in real mode (a `--mock-agent` fixture is already the complete answer, so nothing is pushed live), but it only implements `create` / `run` / `cancel` / `history` / `delete` / `tool_result` (from CLI **0.1.74**) and `agent/complete` — use `anna-app dev` for everything else, including `agent/session.catalog` and `attach()`.
- `anna-app dev` answers `agent/session.run.status` and `agent/session.frames` from its own process, not from the platform. From CLI **0.1.74** the status is the run's real outcome however long the run was and however many runs followed it, and `frames` replays a stream's newest 4096 frames (the platform archives the newest 20,000 per run). Earlier CLI versions report a run of more than 4096 frames as `running` forever, and report an old run as `running` again once 16 newer streams have started.
- CLI **0.1.68** is also the first version in which `anna-app dev` and `anna-app executa dev` answer `run` in the production shape. Earlier versions of `anna-app dev` answered a bundled Executa with only `{stream_id, run_id}` and routed the frames to the page instead, reported `agent/session.history` as `not_supported`, and rejected `agent/session.list` / `refresh` / `run.status` / `frames` with `-32601` — upgrade rather than working around it.

## Error codes

| Code     | Name                              | Meaning                                        |
|----------|-----------------------------------|------------------------------------------------|
| `-32041` | `AGENT_NOT_GRANTED`               | No `sampling_token` in the invoke context — cannot happen for an installed, enabled Executa |
| `-32042` | `AGENT_INVALID_SUBMODE`           | `kind=agent` without a valid submode           |
| `-32043` | `AGENT_FIXED_REQUIRES_CLIENT_ID`  | `kind=fixed` without `fixed_client_id`         |
| `-32044` | `AGENT_UNKNOWN_SESSION`           | `app_session_uuid` not in the host cache       |
| `-32045` | `AGENT_INVALID_UUID`              | uuid not owned by `(this user, this plugin)`   |
| `-32046` | `AGENT_NEXUS_ERROR`               | Upstream nexus failure                         |
| `-32048` | `AGENT_TOOL_NOT_GRANTED`          | Requested a tool outside the session's effective tool set (`granted_tools`) |
| `-32049` | `TOOL_CALL_NOT_PENDING`           | `agent/session.tool_result` for a call that is no longer waiting — already answered, timed out, cancelled, or unknown. Safe to ignore |

`AgentError` shares its base class with `SamplingError` in the Python / Node SDKs, so a single `except SamplingError` covers both surfaces.

## Minimal Python example

```python
import sys
from executa_sdk import (
    SamplingClient, AgentSessionClient, AgentError,
)

# both clients share your stdout writer
agent = AgentSessionClient(write_frame=_write_frame)
sampling = SamplingClient(write_frame=_write_frame)

# multi-turn (L2)
session = await agent.create(kind="agent", agent_submode="auto")
async for frame in session.run("Plan my week."):   # yields each frame as it arrives
    if frame["event"] == "delta":
        sys.stderr.write(frame["text"])
    elif frame["event"] == "final":
        reply = frame["text"]
await session.delete()

# continue an existing session by uuid — your own, or one the hosting App's page created
session = await agent.attach(saved_uuid)

# which tools would a session created in this invoke resolve?
catalog = await agent.catalog()

# a session with a tool of your own, executed in this process (see "Session tools")
session = await agent.create(
    tools=[{"name": "count_words", "description": "Count the words in a text exactly.",
            "inputSchema": {"type": "object", "properties": {"text": {"type": "string"}},
                            "required": ["text"], "additionalProperties": False}}],
    tool_handlers={"count_words": lambda args, call: {"words": len(args["text"].split())}},
)

# single-turn (L1) — sugar over sampling
res = await agent.complete(
    messages=[{"role": "user", "content": {"type": "text", "text": "Summarize: ..."}}],
    max_tokens=200,
)
text = res["content"]["text"]
```

In your stdin dispatch loop, route responses by trying both clients in order:

```python
if not agent.dispatch_response(msg):
    sampling.dispatch_response(msg)
```

Messages that do carry a `method` go to `agent.dispatch_notification(msg)` first, so live frames reach `session.run` — see [Wire the notification into your stdin loop](#wire-the-notification-into-your-stdin-loop).

Two complete examples:

- [`examples/anna-app-session-demo`](https://github.com/whtcjdtc2007/anna-executa-examples/tree/main/examples/anna-app-session-demo) — the authoritative session example: an App that drives every session method over both channels (the page's Host API and a bundled Executa's reverse RPC) and continues the same session across them.
- [`examples/python/executa-agent-demo/`](https://github.com/whtcjdtc2007/anna-executa-examples/tree/main/examples/python/executa-agent-demo) — a minimal standalone plugin (manifest, and the tools `ask_agent`, `ask_complete` and `ask_with_tools`).
- [`examples/anna-app-session-tools-demo`](https://github.com/whtcjdtc2007/anna-executa-examples/tree/main/examples/anna-app-session-tools-demo) — session tools executed in the page or in a bundled Executa.

## Symmetry with anna-app

Same lifecycle and the same underlying stream — the transport and the frame envelope differ. An iframe receives each upstream frame live over `rpc.stream`, in its raw shape; a plugin receives the same frames normalized — live as `agent/session.frame` notifications, and again as the complete array in the response:

```ts
// inside an anna-app iframe
const session = await anna.agent.session({ submode: "auto" });
for await (const frame of session.run({ content: "Plan my week." })) {
  const text = frame.event === "sse" ? frame.choices?.[0]?.delta?.content : undefined;
  if (text) render(text);
}
await session.delete();
```

## SDK summary

| Language | Entry point                                                                                                                                       |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Python   | [`executa_sdk.AgentSessionClient`](https://github.com/whtcjdtc2007/anna-executa-examples/blob/main/sdk/python/executa_sdk/agent.py)               |
| Node.js  | [`AgentSessionClient`](https://github.com/whtcjdtc2007/anna-executa-examples/blob/main/sdk/nodejs/agent.js) in `@anna/executa-sdk` ≥ 0.3.0          |
| Go       | [`agent.Client`](https://github.com/whtcjdtc2007/anna-executa-examples/blob/main/sdk/go/agent/agent.go) — package `sdk/go/agent`                    |

The three SDKs expose the same methods and behave the same way:

| Python | Node.js | Go | Reverse RPC |
|--------|---------|----|-------------|
| `client.create` | `create` | `Create` | `agent/session.create` |
| `client.attach` | `attach` | `Attach` | `agent/session.refresh` |
| `client.catalog` | `catalog` | `Catalog` | `agent/session.catalog` |
| `client.list` | `list` | `List` | `agent/session.list` |
| `client.refresh` / `session.refresh` | `refresh` | `Refresh` | `agent/session.refresh` |
| `client.frames` | `frames` | `Frames` | `agent/session.frames` |
| `client.complete` | `complete` | `Complete` | `agent/complete` |
| `session.run` | `run` | `Run` | `agent/session.run` + `agent/session.frame` |
| `session.cancel` | `cancel` | `Cancel` | `agent/session.cancel` |
| `session.run_status` | `runStatus` | `RunStatus` | `agent/session.run.status` |
| `session.history` | `history` | `History` | `agent/session.history` |
| `session.delete` | `delete` | `Delete` | `agent/session.delete` |
| `session.tool_result` | `toolResult` | `SubmitToolResult` | `agent/session.tool_result` |

`run` yields frames from an async iterator in Python and Node.js. In Go, `Run` blocks until the response arrives and hands each frame to `RunOptions.OnFrame`, in order and exactly once.

## Common pitfalls

- **Always declare both `llm.sample` and `llm.agent.auto`.** L1 (`agent/complete`) is gated by `llm.sample`; L2 by `llm.agent.auto`. Missing either gives `-32041` with no further hint.
- **Re-attach a stored `app_session_uuid` before you use it.** The host's token cache is in-process, so after the host restarts — or for a session you did not create — `run` / `cancel` / `history` fail as an unknown session until you call `agent.attach(uuid)` (`agent/session.refresh`). If the session has expired, create a new one.
- **Don't `process.exit()` between `create` and `delete`.** Same rule as sampling — the dispatch loop must stay alive.
- **A run of more than 4096 frames needs live frames.** If it ends with `-32046` and `…could not be delivered live…`, do not retry as is: send `stream: true` and route notifications to the SDK (see [Limits and recovery](#limits-and-recovery)).

## See also

- [Sampling — LLM Calls Without an API Key](/developers/tools/executa-sampling) — the L1 wire pattern this builds on
- [Lifecycle & Capability Negotiation](/developers/tools/executa-lifecycle)
- [Persistent Storage](/developers/tools/executa-storage) — sister reverse-RPC capability
- [App-Side LLM & Agent API](/developers/apps/llm-and-agent) — the same surface from the iframe-app side (parity reference)
