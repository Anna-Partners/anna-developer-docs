---
title: "App UI Host API"
description: "RPC namespaces and methods your iframe can call on the host, with current implementation status."
section: apps
slug: app-ui-host-api
order: 14
updated: 2027-01-02
estimated_minutes: 6
category: "App UI"
---

Every call from your iframe goes through `postMessage → Host Bridge → POST /api/v1/anna-apps/runtime/rpc → anna_app_rpc_dispatcher.dispatch`. The dispatcher authenticates the call — `decode_window_token(t)` against the JWT bound to `(window_uuid, user_id, app_id, version_id)` (TTL 120s, audience `anna-app-window`) — then dispatches to the namespace handler.

**There is no method-level ACL and no per-app user grant.** Every method below is available to an installed, enabled App; the user's CU quota is the only usage gate. The only manifest-driven checks are the nine [capability declarations](/developers/apps/app-manifest#capability-declarations): `credentials.*` for undeclared providers, `storage.*` / `files.*` for undeclared cross-app scopes, and `tools.invoke` for an Executa outside `required_executas` / `optional_executas` fail with `permission_denied`; `share.*`, `conversation.*`, `peers.*`, `terminal.*` and `preview.*` without their `ui.host_api.<name>: true` fail with `<name>_not_declared`. (The ninth, `automations`, has no Host API: it gates the Executa's [`automations/*` reverse RPCs](/developers/apps/app-automations#starting-other-apps).) Any failure returns `{ ok: false, error: { code, message, details? } }`.

## RPC envelope

```jsonc
// Request (sent via postMessage; Host Bridge forwards to backend)
{
  "id":          "<correlation>",
  "window_uuid": "<wid>",
  "ns":          "<namespace>",
  "method":      "<method>",
  "args":        { … }
}

// Response
{
  "id": "<correlation>",
  "ok": true,
  "result": { … }
}
// or
{
  "id": "<correlation>",
  "ok": false,
  "error": { "code": "permission_denied", "message": "…", "details": {…} }
}
```

The SDK wraps this for you — see [App UI SDK](/developers/apps/app-ui-sdk).

## Namespaces

Status legend:
- ✅ implemented
- ⏳ stub (defined; returns `not_implemented`)

### `window`

| method | status | args | result |
|---|---|---|---|
| `hello` | ✅ | `{ client_info? }` | `{ window_uuid, app_id, version_id, view_meta, capabilities, entry_payload, runtime_state, geometry }` — sent automatically by SDK |
| `ready` | ✅ | `{}` | `{}` — emitted after first paint |
| `heartbeat` | ✅ | `{}` | `{}` — every 10 s |
| `set_title` | ✅ | `{ title: string (1..120) }` | `{}` — broadcasts SSE `title_changed` |
| `resize` | ✅ | `{ w, h }` (clamped to view min/max) | `{ w, h }` — persists geometry |
| `focus` | ✅ | `{}` | `{}` — bumps z-index, broadcasts SSE `window_focus_changed` |
| `close` | ✅ | `{ reason?: string }` | `{}` — sets `status=closed`, broadcasts SSE `close_view` |
| `open_view` | ✅ | `{ view: string, payload?: any }` | `{ window_uuid }` — opens (or focuses) another view of the same app |
| `report_error` | ✅ | `{ message, stack?, context? }` | `{}` — logged server-side as `crashed` if fatal |

### `tools`

| method | status | args | result |
|---|---|---|---|
| `list` | ✅ | `{}` | `{ tools: [{ tool_id, plugin_name, tool_name, description, input_schema }] }` — the Executas in `required_executas` / `optional_executas` |
| `invoke` | ✅ | `{ tool_id, method?, args, timeoutMs? }` | `{ result }` — routes via NATS to the user's online Anna Agent; `timeoutMs` clamped to **1–180 s** (default 65 s) |
| `invokeAsync` | ✅ | `{ tool_id, method?, args?, timeoutMs?, clientTag? }` | `{ jobId, state: "queued", deadlineMs }` — returns immediately; see [Async tool jobs](#async-tool-jobs-invokeasync) |
| `getJob` | ✅ | `{ jobId, sinceSeq?, limit? }` | `JobSnapshot` — authoritative state + incremental progress slice |
| `cancelJob` | ✅ | `{ jobId, reason? }` | `{ jobId, state, cancelled }` — idempotent |
| `listJobs` | ✅ | `{ tool_id?, state?, clientTag?, since?, limit? }` | `{ jobs: JobSnapshot[], truncated }` — reload-recovery entry point |

The window may invoke **any** `tool_id` declared in `required_executas` / `optional_executas` — those two arrays are the only allow-list (`tool_id` outside them → `permission_denied`). The Executa must be installed and enabled for the user: `required_executas` are installed with the App, `optional_executas` are not. The legacy `host_api.tools` narrowing list is dropped on ingest (refs it named are folded into `optional_executas`).

`method` is **required** when `tool_id` was minted ad-hoc (`tool-{handle}-{slug}-{uniq}` form). For Executas with a registered `(plugin_name, tool_name)`, the dispatcher resolves it from the catalogue and `method` is optional.

#### Per-call timeout (`timeoutMs`)

`tools.invoke` accepts an optional `timeoutMs` integer that bounds the host wait for a single call:

| Bound | Value | Source |
|---|---|---|
| Hard minimum | `1000` ms | `InvokeTimeoutPolicy.min_ms` |
| Hard maximum | `90000` ms | `InvokeTimeoutPolicy.max_ms` |
| Default (omitted or `null`) | `65000` ms | `InvokeTimeoutPolicy.default_ms` (fallback: manifest `tool.timeout`) |
| Host grace | `+2000` ms | added to the plugin-facing deadline so cancel/ack can land |

> **Why 90 s?** `tools.invoke` rides a single held-open HTTP request from
> the browser through the public edge (Cloudflare), whose held-request
> ceiling is ≈100 s. A larger budget could never deliver its result: the
> edge would cut the connection first and the app would receive an opaque
> HTML error page instead of JSON. Tools that legitimately need more than
> 90 s must use the async job channel — see
> [Async tool jobs](#async-tool-jobs-invokeasync) below.

Values below `min_ms` are rejected with `invalid_arg`; values above `max_ms` are clamped. When a clamped call later times out, `error.details` carries both `timeout_ms` (effective) and `requested_timeout_ms` / `max_timeout_ms` so the app can tell its requested budget was reduced. The clamped value is forwarded to the matrix Agent as `params.timeout`, and a wall-clock `params.deadline_ms` is propagated to the plugin so reverse-RPC subcalls (storage / image / upload) can size their own waits via the SDK's `ctx.remaining_s()` (Python) / `ctx.remainingS()` (Node) helpers.

When the host wait elapses the call rejects with:

| Code | Meaning |
|---|---|
| `tool_timeout` | The plugin did not return a response within the (clamped) `timeoutMs` window. The host also sends a best-effort `_cancel_invoke` command to the Agent, which stops the in-flight invocation and reaps the plugin's whole subprocess tree (e.g. a hung headless Chrome). |
| `subcall_timeout` | A reverse-RPC subcall (storage/image/upload) timed out while the outer `tools.invoke` was still within its deadline. Same wire shape, but `error.details.subcall` identifies the channel. |

#### Result size and integrity

Successful `tools.invoke` results are delivered to the bundle **verbatim** —
the platform never truncates or rewrites string fields inside a result.
(An earlier server-side 32 000-character clamp, designed for LLM chat context
and mistakenly applied to app data, corrupted HTML and base64 payloads while
still reporting success — removed, forum #320.)

The size contract is instead explicit:

| Channel | Limit | Over-limit behavior |
|---|---|---|
| `tools.invoke` (sync) | **~4 MiB** for the full serialized result (payload + envelopes), bounded by the NATS transport `max_payload` (4 194 304 bytes) | Call rejects with `result_too_large`; `error.details` carries `{size, max, retriable: false}` |
| `tools.invokeAsync` (job) | **256 KB** result cap | Job fails with `result_too_large` |

Content larger than these caps must not be returned inline: upload it via
`host/uploadFile` (Executa side) or APS `files/*` and return a reference
instead. There is **no** intermediate per-string-field limit — payloads such
as a 100 KB HTML document or a 200 KB base64 data URL pass through unchanged
as long as the whole result fits the channel cap.

**Request arguments.** Synchronous `tools.invoke` arguments ride the same
NATS channel as results, so the same **~4 MiB** ceiling (args + envelopes)
applies to the request side. The async channel caps args at **64 KB**
(`invalid_arg` on excess). Ship large inputs by reference (APS `files/*` /
`host/uploadFile`), not inline.

**Local dev parity.** `anna-app dev` (CLI ≥ 0.1.54, `anna-app-runtime-local`
≥ 0.2.0a24) enforces the same **~4 MiB** sync-result boundary with the same
`result_too_large` error — an app hits the limit on your laptop, not in
review. The harness's stdio transport additionally caps any single JSON-RPC
frame at **16 MiB** (sized for inline `host/uploadFile` reverse-RPC frames);
oversized frames are rejected with a structured `frame_too_large` error
(`data: {frame_bytes, max_frame_bytes}`) while the bridge and the plugin
process keep serving subsequent calls. Earlier harness versions failed at
64 KiB with misleading `python bridge exited` / `executa process exited`
errors (forum #338) — upgrade the CLI if you see those.

Example:

```ts
import { AnnaAppRuntime } from "/static/anna-apps/_sdk/latest/index.js";

const anna = await AnnaAppRuntime.connect();
try {
  const { result } = await anna.tools.invoke({
    tool_id: "tool-acme-summarize",
    args: { text },
    timeoutMs: 30_000,
  });
  render(result);
} catch (err) {
  if (err.code === "tool_timeout") {
    showRetryBanner("The tool took too long — try a shorter input.");
  } else {
    throw err;
  }
}
```

#### Async tool jobs (`invokeAsync`)

> Design: `docs/design/anna-app-tools-invoke-async-jobs.md`. Requires
> dispatcher ≥ 0.19.0 (SDK `@anna-ai/app-runtime` ≥ 0.15.0); older hosts
> reject the new methods with `not_implemented`.

**When to use which channel:**

| Situation | Channel |
|---|---|
| Tool finishes in < 90 s | `tools.invoke` (simplest) |
| Tool may exceed 90 s, or you don't want to block the UI | `tools.invokeAsync` / `invokeAsyncAwait` |
| Need progress UI / cancel / survive page reloads | `tools.invokeAsync` family only |

`invokeAsync` creates a **job** and returns `{jobId, state: "queued",
deadlineMs}` immediately — no long-held HTTP request anywhere in the
chain. The job's lifecycle is
`queued → running → succeeded | failed | cancelled | expired`; state is
owned by the host (survives reloads) and is delivered to the app two ways:

1. **Push** — the host emits `tool_job` window events
   (`{job_id, tool_id, state, seq, event, terminal}`) as progress folds in.
   Events are a latency optimisation: they never carry the result, and
   losing one is harmless because of …
2. **Poll** — `getJob({jobId, sinceSeq})` is the single source of truth:
   authoritative `state`, the `result` (on `succeeded`), a structured
   `error` (on `failed`/`cancelled`/`expired`) and the progress slice with
   `seq > sinceSeq`.

**The easy path** — `anna.tools.invokeAsyncAwait(args, opts?)` wraps all of
the above (event subscription + adaptive polling fallback + abort wiring)
and resolves with the plugin's result payload:

```ts
const ctl = new AbortController();
cancelBtn.onclick = () => ctl.abort();          // → cancelJob

try {
  const result = await anna.tools.invokeAsyncAwait(
    {
      tool_id, method: "run_steps",
      args: { steps: 100 },
      timeoutMs: 30 * 60_000,                   // job deadline (60s..24h)
      clientTag: "render-batch-7",              // your recovery key
    },
    {
      onProgress: (ev) => bar.update(ev.data),  // {seq, type, data}
      signal: ctl.signal,
    },
  );
  render(result);
} catch (err) {
  switch (err.code) {
    case "cancelled":     /* user aborted */ break;
    case "tool_timeout":  /* job hit its deadline (state=expired) */ break;
    case "tool_failed":   /* plugin returned failure; err.details */ break;
    case "wait_timeout":  /* client wall clock elapsed — the job may
                             still be running; recover via err.jobId */ break;
    case "job_quota_exceeded": /* 50 active jobs per user — err.details.{active,max_active,scope} */ break;
    case "long_job_capacity":  /* agent admitted (running+queued) long jobs full —
                                  retry after err.details.retry_after_ms */ break;
    default: throw err;
  }
}
```

**Reload recovery recipe** — job state lives on the host, so a reloaded
iframe can re-adopt its jobs:

```ts
const { jobs } = await anna.tools.listJobs({
  clientTag: "render-batch-7",
  state: ["queued", "running"],
});
for (const job of jobs) {
  let seq = 0;                                   // or job.lastSeq to skip history
  for (;;) {
    const snap = await anna.tools.getJob({ jobId: job.jobId, sinceSeq: seq });
    snap.progress.forEach(renderProgress);
    if (snap.progress.length) seq = snap.lastSeq;
    if (["succeeded", "failed", "cancelled", "expired"].includes(snap.state)) break;
    await sleep(2000);
  }
}
```

**Limits & behaviours to design for:**

- `timeoutMs` is the **job deadline**: default 30 min, clamped to
  [60 s, 24 h]. Deadline elapsed → `state: "expired"`, error
  `tool_timeout`, and the host cancels the agent-side execution.
- Per-user active job quota: **50** (`job_quota_exceeded`; per user, shared
  across apps / windows / agents; counts `queued` + `running`; `details`
  carries `active` / `max_active` / `scope`).
- Per-agent long-job slots: **30 running** (same as the sync `tools.invoke`
  channel); further jobs **queue on the agent** — you receive a progress
  event `{type: "queued", data: {position, max_concurrent}}` and the job stays
  `queued` until a slot frees — up to **100 admitted**; beyond that
  `long_job_capacity` with `details.{max_concurrent, max_admitted, active,
  queued, retry_after_ms}`. In practice the per-user quota is hit first.
  Queue time counts against `timeoutMs`.
- Progress: plugins emit via the Executa SDK's `emit_progress` (budget: 50/s
  per job **and 200/s per user**, excess dropped — heartbeats, `queued` and
  terminal events are never dropped; latest 500 events kept; ≤8 KB each;
  history readable via `getJob` for 24 h after the deadline). Heartbeats
  update `lastHeartbeatAt` but are not pushed.
- **Concurrency is not speed.** Slots only guarantee a burst is never
  rejected. Heavy per-invoke resources (headless browsers, GPU) run inside
  your executa on the agent's sandbox (cloud agents: 4 vCPU / 4 GB) and are
  **not** throttled by the platform beyond these slots — cap them inside
  your executa (e.g. 3–4 concurrent Chrome renders, queue the rest); 30
  parallel renders will OOM the whole agent, not just one job.
- Need more? Post on the forum with your app id and workload shape.
- Result cap: 256 KB. Bigger payloads must go through `host/uploadFile`
  and return a reference (`result_too_large` otherwise).
- `invokeAsync` rejects with `agent_unavailable` when the host could not hand
  the job to the Agent. If a job was already created, it is recorded as `failed`
  and `details.job_id` names it; submit it again. With `details.reason:
  "no_ack"` the Agent did not confirm the command in time, and in rare cases it
  did receive it, so make a tool with side effects safe to run twice. From host
  **1.1.0-beta.293** you get the same error when the host cannot record the
  job's progress and result; the tool has not run. Earlier hosts ran it and left
  the job `queued` until its deadline.
- A job that fails with `executa_not_deployed` found no plugin on the Agent —
  its files were deleted, for example. The host repairs the deployment but does
  **not** run the job again, because it cannot know whether the job had side
  effects; submit it again if that is safe (host **1.1.0-beta.277** or later;
  earlier hosts reported `tool_failed`).
- Cancel is **cooperative and idempotent**: the agent first cancels the
  command task gracefully (the plugin process and its other invokes are
  untouched), falling back to process-group kill after 500 ms.
- `jobId` matches `^tjob_[0-9a-f]{32}$` and equals the plugin-side
  `invoke_id` — one id across app, host, agent and audit logs.
- Cross-user access is always `job_not_found` (no existence oracle).
- Local dev parity: `anna-app dev` implements the full job lifecycle
  in-process (only difference: jobs are not persisted across harness
  restarts). See the official demo `anna-app-long-task-demo`.

### `chat`

> **Deprecated.** `chat.append_artifact` and `chat.write_message` still return successfully, but the dashboard no longer has a conversation surface, so nothing renders what they send. Do not build on them. For conversations your App owns, use [`conversation.*`](#conversation).

| method | status | args | result |
|---|---|---|---|
| `append_artifact` | ⚠️ deprecated | `{ artifact: { kind: "app_event"\|"text"\|"image"\|…, summary?, data?, payload_ref?, app_slug? } }` — note the **nested `artifact` wrapper** and the `data` field (inline JSON); a flat arg object or a `payload` field is silently dropped | `{ artifact_id }` — emits an `artifact_appended` event that no surface displays any more |
| `write_message` | ⚠️ deprecated | `{ role, content }` | `{ message_id }` — never persisted; emits an event that no surface displays |

### `conversation`

Durable conversations with the user's memory, persisted history and full agent, isolated per App. Requires `ui.host_api.conversation: true` in the manifest. Methods: `conversation.list` / `conversation.create` / `conversation.update` / `conversation.delete` / `conversation.messages` / `conversation.send` / `conversation.status` / `conversation.cancel` / `conversation.modify` / `conversation.options`. Full guide: [Durable conversations](/developers/apps/app-ui-conversation).

### `peers`

Cross-user messaging: one user's copy of your App exchanges opaque events with another user's copy, with consent, blocking and gapless ordering, isolated per App. Requires `ui.host_api.peers: true` in the manifest. Methods: `peers.me` / `peers.lookup` / `peers.keys.publish` / `peers.channel.open` / `peers.channel.list` / `peers.channel.respond` / `peers.channel.leave` / `peers.channel.append` / `peers.channel.read` / `peers.block` / `peers.report`, and `peers.blob.create` / `peers.blob.url` for attachments up to 20 MiB (dispatcher ≥ 0.38.0). A deployment that has not enabled it answers `not_implemented`. Full guide: [Cross-user messaging](/developers/apps/app-ui-peers).

| method | status | args | result |
|---|---|---|---|
| `list` | ✅ | `{}` | `{ conversations: Conversation[] }` — may be empty; nothing is created for you |
| `create` | ✅ | `{ name?, override_model?, tools_disabled? }` | `Conversation` — `zen` is deprecated and ignored |
| `update` | ✅ | `{ conversation_uuid, name?, is_pinned?, override_model?, thinking?, pinned_agent_id?, pinned_mentions? }` | `Conversation` |
| `delete` | ✅ | `{ conversation_uuid }` | `{ deleted: true }` |
| `messages` | ✅ | `{ conversation_uuid, limit?, after_id? }` | `{ messages, … }` — persisted history |
| `send` | ✅ | `{ conversation_uuid, message, attachments?, executa_ids?, app_ids?, mention_modes?, thinking? }` | `{ task_id, stream_id }` — frames arrive as `rpc.stream` events on `stream_id` |
| `status` | ✅ | `{ conversation_uuid }` | `{ task, stream_id }` — `task` is `null` when idle |
| `cancel` | ✅ | `{ conversation_uuid, task_id, reason? }` | Stops the running task |
| `modify` | ✅ | `{ conversation_uuid, task_id, instruction }` | Sends a correction to the running task |
| `options` | ✅ | `{}` | `{ models, executas, agents, settings }` |

### `terminal`

Interactive shell sessions in a pseudo-terminal on the user's own Agent (local or Cloud). Requires `ui.host_api.terminal: true` in the manifest and dispatcher ≥ 0.39.0. Use the SDK's `anna.terminal` rather than the wire methods: session input, output, resize and flow control are relayed by the host page straight to the Agent and are not Host API calls. Hosts without the realtime channel answer `not_supported`; `anna-app dev` answers `not_implemented`. Full guide: [Interactive terminal](/developers/apps/app-ui-terminal).

| method | status | args | result |
|---|---|---|---|
| `terminal.targets` | ✅ | `{}` | `{ agents, default_client_id }` — never wakes a Cloud Agent |
| `terminal.list` | ✅ | `{ client_id }` | `{ state, sessions }` — never wakes a Cloud Agent |
| `terminal.open` | ✅ | `{ client_id, cols, rows, cwd? }` | Session info. Wakes a suspended Cloud Agent |
| `terminal.attach` | ✅ | `{ client_id, sid, cols, rows }` | Session info. Takes the session over from its previous viewer |
| `terminal.close` | ✅ | `{ client_id, sid? }` | `{ closed }` — without `sid`, every session on the Agent |

### `preview`

Serves an HTTP server listening on `localhost:<port>` of the user's own Agent (local or Cloud) to the user's own browser, under its own HTTPS origin. Requires `ui.host_api.preview: true` in the manifest and dispatcher ≥ 0.41.0. `client_id` defaults to the Agent that runs the App's Executas. Guide: [Port preview](/developers/apps/app-ui-preview).

| method | status | args | result |
|---|---|---|---|
| `preview.open` | ✅ | `{ port, path?, client_id? }` | `{ preview_id, port, origin, auth_url, state }` — idempotent per Agent and port. Wakes a suspended Cloud Agent |
| `preview.list` | ✅ | `{ client_id? }` | `{ state, previews }` — never wakes a Cloud Agent; call it once a minute while a preview is visible |
| `preview.close` | ✅ | `{ preview_id?, client_id? }` | `{ closed }` — without `preview_id`, every preview on the Agent |

### `storage` (per-window `runtime_state`, or APS in nexus)

In the local-dev harness (`anna-app dev`) these handlers operate on the
window's 256 KB `runtime_state` blob. In production they are
overridden at startup to talk to **Anna Persistent Storage (APS)** —
`scope='app'`, `owner_id=window.app_id` — so values are durable across
window lifetimes. `storage.get` / `storage.set` / `storage.delete` /
`storage.list` need no declaration for your own `scope=app` bucket; `scope`
= `user` / `tool` / another owner's `app` requires the matching
[`storage.scopes`](/developers/apps/app-manifest#capability-declarations)
entry (otherwise `permission_denied`).

| method | status | args | result |
|---|---|---|---|
| `get` | ✅ | `{ key }` | `{ value, etag?, generation?, exists? }` |
| `set` | ✅ | `{ key, value, if_match?, metadata?, tags?, ttl_seconds? }` | `{ ok: true }` (runtime_state) or `{ etag, generation, size_bytes }` (APS) |
| `delete` | ✅ | `{ key, if_match? }` | `{ ok: true }` / `{ deleted: true }` |
| `list` | ✅ | `{ prefix?, cursor?, limit?=100 }` | `{ items: [{ key, etag, size_bytes, metadata, tags, updated_at }], next_cursor }` |
| `quota` | ✅ 0.35.0 | `{}` | `{ used_bytes, quota_bytes, entries_count, percent, plan_name, plan_label }` — the **user's** global storage quota |

`storage.quota` takes no arguments and needs no declaration. Quota is
enforced per user across every scope and every app's bucket, so this is the
only correct denominator for a "storage used" bar — do not sum `list`
results. `quota_bytes` is `-1` when the plan is unlimited; `percent` is a
`0`–`1` fraction (`0` when unlimited). Only aggregate numbers are returned,
never keys or values. `anna-app dev` answers `not_implemented` in its default
in-memory storage mode and returns the real quota with `--storage aps`
(CLI ≥ 0.1.68) — degrade silently (hide the bar) on `not_implemented`.

`list` always returns the APS shape; the runtime_state backend fills
`metadata`/`tags`/`updated_at` with `null` and synthesises a weak
`W/"1-<digest>"` etag from the value. `if_match` lets `set` and `delete`
fail with `precondition_failed` instead of silently clobbering a
concurrent write.

### `agent`

Multi-turn, tool-using agent sessions bound to the user's quota. See
[LLM & Agent](/developers/apps/llm-and-agent) for the streaming frame shape.
Both submodes are available to every installed App. `host_api.agent.tools`
only declares the **local-device** (host-kit) tools a session may use —
server-side tools need no declaration.

| method | status | args | result |
|---|---|---|---|
| `session.create` | ✅ | `{ submode: "auto"\|"fixed", fixed_client_id?, tools?, persistent? }` | `{ app_session_uuid, … }` — mints an `app_session_token` (one per submode per window) |
| `session.run` | ✅ | `{ content, allowed_tools? }` | streaming frames (see [LLM & Agent](/developers/apps/llm-and-agent)) |
| `session.cancel` | ✅ | `{ run_id }` | `{}` |
| `session.history` | ✅ | `{ limit?, before? }` | `{ messages: […] }` |
| `session.list` | ✅ | `{ include_expired? }` | `{ sessions: […] }` |
| `session.delete` | ✅ | `{}` | `{ deleted: true }` |
| `session.refresh` | ✅ | `{}` | `{ … }` — re-mints the session token before expiry |
| `session.tool_result` | ✅ | `{ app_session_uuid, call_id, content?, attachments?, is_error? }` | `{ accepted, truncated }` — answers a `tool_call` frame of a session created with `tools` (see [Custom tools](/developers/apps/llm-and-agent#307-custom-tools-your-apps-own-functions-as-tools)) |
| `session.catalog` | ✅ | `{}` | `{ platform_tools: [{ name, description, dev_safe, risk_group, declared_in_manifest, eligible, blocked_by? }], manifest_declared: [...], declared_wildcard }` — the tool surface available to sessions of this window |

### `image`

Host-mediated image generation / editing — no provider key in the bundle,
no declaration needed.

| method | status | args | result |
|---|---|---|---|
| `generate` | ✅ | `{ prompt, n?, size?, aspect_ratio?, model?, params?, fit?, reference_image_urls?, modelPreferences? (legacy) }` | `{ images: [{ url, r2_key, width, height, … }], model, requestedSize, size, sizeAdjusted, aspectRatio, fit, params, ignoredParams, usage }` |
| `edit` | ✅ | `{ prompt, image_url, mask_url?, n?, size?, aspect_ratio?, model?, params?, fit? }` | same shape as `generate` |
| `generateAsync` | ✅ 0.29.0 | same as `generate` + `{ clientTag?, idempotencyKey? }` | `{ jobId: 'ijob_…', kind: 'image', state: 'queued', estimatedCostCU, deadlineAt, idempotentReplay }` — async job, see [media page](/developers/apps/app-ui-media#image-async-jobs-re-signing) |
| `editAsync` | ✅ 0.29.0 | same as `edit` + `{ clientTag?, idempotencyKey? }` | same as `generateAsync` |
| `getJob` | ✅ 0.29.0 | `{ jobId }` | `ImageJobView` — `result.images[].url` re-signed on every call |
| `cancelJob` | ✅ 0.29.0 | `{ jobId }` | `{ jobId, state: 'cancelled', refunded: true }` \| `{ jobId, state: 'running', cancelPending: false }` |
| `listJobs` | ✅ 0.29.0 | `{ state?, clientTag?, limit?, cursor? }` | `{ jobs, nextCursor }` — image jobs only |
| `resign` | ✅ 0.29.0 | `{ r2Keys: string[] }` (1–20) | `{ urls: [{ r2Key, url, expiresIn }] }` — re-sign already-paid artifacts for 7 days; any foreign key → whole call `IMAGE_ASSET_NOT_FOUND` |

**Model selection** mirrors `audio.speak`: `model` (exact, case-insensitive name
from `llm.catalog({ serviceType: 'image_gen' })`) → `modelPreferences.hints`
(legacy, miss falls back silently) → the user's `image_gen` preference →
platform default. An unknown / non-image `model` fails with
`IMAGE_MODEL_UNAVAILABLE (-32110)` and `data.allowed` lists the valid names.

**Size semantics.** Each model declares its size space in
`capabilities.options` (`size.values` + optional `size.custom` constraints,
`aspect_ratio.values`, `resolution.values`; `capabilities.sizeInput` tells you
which one drives the output). `fit` picks the policy:

- `fit: "nearest"` (default — unchanged for existing Apps): the host picks the
  closest supported size **without changing orientation** (a 9:16 request never
  becomes a square), and echoes `requestedSize` / `size` / `sizeAdjusted`.
  If no same-orientation candidate exists it fails rather than silently
  switching orientation.
- `fit: "strict"`: anything outside the declared space fails with
  `IMAGE_SIZE_UNSUPPORTED (-32111)` and `data.allowed = { values, custom }` (or
  `{ aspectRatios, resolutions }` for aspect-ratio models).

Recommended flow: read `options.size.values` (or `aspect_ratio.values`) from the
catalogue, build your picker from it, then request with `fit: "strict"`. The
default may become `strict` in a future Host API major version.

**Params.** `params` carries any key from `capabilities.options`
(`quality`, `resolution`, `output_format`, `enable_web_search`,
`thinking_level`, …; the same keys are still accepted top-level for
compatibility, `params` wins). Values are validated against the model's schema
(`IMAGE_OPTION_INVALID (-32112)`, `data.{key, reason, allowed}`); keys the model
does not declare are dropped and listed in `ignoredParams`. `n` above the
model's `maxN` or the platform per-call cap (4) fails with
`IMAGE_PER_CALL_EXCEEDED (-32107)` and `data.allowed.maxN`.

Catalogue entries also carry `isPlatformDefault` (who the host routes to when
the user has no `image_gen` preference) and per-image CU pricing
(`pricing.cuPerImage`, `cuByResolution`, `cuBySizeQuality`, `cuByMaxPixels`,
`surcharges`). Users set an account-level default under `/llm → Specialized
Models`.

### `video`

Host-mediated **async** video generation. CU is pre-charged on
submit and settled / refunded at the terminal state; progress arrives as
`media_job` SSE events. Full guide: [App UI Media](/developers/apps/app-ui-media).

| method | status | args | result |
|---|---|---|---|
| `generate` | ✅ | `{ prompt, durationSec?, resolution?, aspectRatio?, imageUrl?, modelHint?, clientTag? }` | `{ jobId, state: 'queued', estimatedCostCU, model, … }` |
| `getJob` | ✅ | `{ jobId }` | `{ jobId, state, progress?, result?: { url, expiresIn, … }, billedCostCU? }` |
| `cancelJob` | ✅ | `{ jobId }` | `{ jobId, state, cancelPending }` |
| `listJobs` | ✅ | `{ state?, limit? }` | `{ jobs: [...] }` |

### `music`

Host-mediated **async** music generation — the video surface in a different
modality. CU is pre-charged on submit (per song / per second / per started minute,
whichever unit the model bills in) and settled / refunded at the terminal state;
progress arrives as the same `media_job` SSE events. Every field is validated
against the resolved model's catalogue entry and a feature it cannot deliver
fails with `MUSIC_FEATURE_UNSUPPORTED` (`data.alternatives`) — never a silent
downgrade. `idempotencyKey` replays the same job for 24 h without a second
charge. Full guide: [App UI Media → Music](/developers/apps/app-ui-media#music-async-jobs).

| method | status | args | result |
|---|---|---|---|
| `generate` | ✅ | `{ prompt, lyrics?, instrumental?, durationSec?, format?, referenceImageUrl?, options?, model?, clientTag?, idempotencyKey? }` | `{ jobId: 'mjob_…', kind: 'music', state: 'queued', estimatedCostCU, deadlineAt, idempotentReplay }` |
| `getJob` | ✅ | `{ jobId }` | `{ jobId, state, progress?, result?: { url, mimeType, durationSec, lyrics?, seed?, expiresIn }, billedCostCU? }` |
| `cancelJob` | ✅ | `{ jobId }` | `{ jobId, state: 'cancelled', refunded: true }` · `{ jobId, state: 'running', cancelPending: false }` |
| `listJobs` | ✅ | `{ state?, clientTag?, limit?, cursor? }` | `{ jobs: [...], nextCursor? }` |

### `audio`

Host-mediated **synchronous** speech synthesis and transcription, plus the
**realtime voice session**. Full guides: [App UI Media](/developers/apps/app-ui-media)
(sync) · [App UI Audio Session](/developers/apps/app-ui-audio-session) (realtime).

| method | status | args | result |
|---|---|---|---|
| `speak` | ✅ | `{ text, voice?, format?, speed?, delivery?, modelHint? }` | `{ url \| audioBase64, durationSec, model, billedCostCU }` |
| `transcribe` | ✅ | `{ audioBase64 \| audioUrl, format?, language?, modelHint? }` | `{ text, language, durationSec, model, billedCostCU }` |
| `session` | ✅ **bridge-local** | `anna.audio.session({ llm: 'agent' \| 'none', system?, context?, voice?, language?, speed?, maxDurationSec? })` | `VoiceSession` — `sendAudio` / `flushAudio` / `setContext` / `say` / `interrupt` / `end`; events `asr_* llm_* tts_* say_* interrupted ended …` |

`session` is not a dispatcher RPC: the SDK posts `audio.session.{open, send,
flush, context, say, interrupt, close}` and the **host page's bridge** handles
them locally over its own WebSocket to `/api/v1/anna-apps/runtime/voice`
(nothing reaches `/runtime/rpc`). Any microphone use — the session or
recording for `transcribe` — needs `"browser_permissions": ["microphone"]`
in `manifest.ui` (iframe `allow="microphone 'src'"` +
`Permissions-Policy: microphone=(self)`). See [App UI Browser Permissions](/developers/apps/app-ui-browser-permissions).

### `upload`

Invoke-scoped, transient artifact upload to host R2.

| method | status | args | result |
|---|---|---|---|
| `inline` | ✅ | `{ bytes_b64, mime, purpose, filename? }` | `{ file_ref, url }` |
| `negotiate` | ✅ | `{ mime, purpose, size_bytes }` | `{ upload_url, file_ref }` |
| `confirm` | ✅ | `{ file_ref }` | `{ url, … }` |

### `artifact`

Declared in the dispatcher but stubbed today (`not_implemented`): `artifact.create` / `update` / `delete`. The former `fs.*` / `prefs.get` / `chat.read_history` placeholders were removed from the dispatcher table.

### `share`

Publish rendered static files (finalized `files.*` objects in your app's own scope) as a platform-hosted, long-lived, revocable public URL. Requires `ui.host_api.share: true` in the manifest. Methods: `share.publish` / `share.list` / `share.revoke` / `share.update`. Full guide: [Public share links](/developers/apps/app-public-share).

| method | status | args | result |
|---|---|---|---|
| `publish` | ✅ | `{ paths: string[], entry, title, description?, thumbnail_path?, path_map?, expires_at?, pub_id? }` | `{ pub_id, url, version, entry, title, total_bytes, file_count, status, expires_at, created_at }` — pass `pub_id` to republish (URL unchanged, `version += 1`) |
| `list` | ✅ | `{ cursor?, limit? }` | `{ items: PublicationInfo[], next_cursor? }` — non-revoked publications of this `(user, app)` |
| `revoke` | ✅ | `{ pub_id }` | `PublicationInfo` — the URL turns into a tombstone immediately (CDN residue ≤ 5 min); quota bytes are released |
| `update` | ✅ | `{ pub_id, title?, description?, expires_at? }` | `PublicationInfo` — metadata only, never touches the snapshot |

`llm.complete` / `llm.stream` / `llm.embed` are **implemented** (host-side calls bound to the user's quota) — see [LLM & Agent](/developers/apps/llm-and-agent); `llm.catalog` (media capability / CU-pricing discovery) is covered in [App UI Media](/developers/apps/app-ui-media#discover-before-you-call). `files.*` (APS object storage), `web.*` (host-managed search/fetch), `apps.*` (launcher), `share.*` (public share links — requires `ui.host_api.share: true`), `conversation.*` (durable conversations — requires `ui.host_api.conversation: true`) and `credentials.*` (platform accounts — providers listed in `ui.host_api.credentials`) are implemented nexus-side; `mobile.*` executes only inside the anna-mobile shell.

## What gates a call

1. **Installed and enabled.** The App must be installed by the user and not disabled (`is_enabled`); otherwise the window token is not minted in the first place. Quota exhaustion surfaces as the facade's quota error, not as a permission error.
2. **The declarations**, enforced from the manifest projected onto the window's bound version row: `credentials.*` provider ∈ `ui.host_api.credentials`; `share.*` requires `ui.host_api.share: true` (fails with `share_not_declared`); `conversation.*` requires `ui.host_api.conversation: true` (fails with `conversation_not_declared`); `peers.*` requires `ui.host_api.peers: true` (fails with `peers_not_declared`); `terminal.*` requires `ui.host_api.terminal: true` (fails with `terminal_not_declared`); `preview.*` requires `ui.host_api.preview: true` (fails with `preview_not_declared`); `storage.*` / `files.*` cross-app scope ∈ `storage.scopes`; `tools.*` `tool_id` ∈ `required_executas` ∪ `optional_executas` (and that Executa installed and enabled). Each other failure is `permission_denied`.

For **working-draft installs** (`0.0.0-draft`) the manifest is re-projected on every `anna-app apps push`, so a newly declared provider / scope / executa takes effect immediately for already-open draft windows — no reinstall needed (a newly added `required_executas` entry still needs the Executa installed, which `apps install` does).

## Error codes

| Code | When |
|---|---|
| `invalid_token` | JWT expired, signature mismatch, or `wid` does not match `window_uuid` |
| `permission_denied` | `credentials` provider not in `ui.host_api.credentials`; storage scope not in `storage.scopes`; `tools.*` `tool_id` not in `required_executas` / `optional_executas` |
| `invalid_arg` | Pydantic validation failure on `args` |
| `not_found` | window closed; storage key missing |
| `agent_unavailable` | `tools.invoke` could not route to [the window's Agent](/developers/apps/app-ui-sdk#the-windows-agent) (no NATS listener). It is never routed to another Agent. `tools.invokeAsync` also returns it when the job could not be dispatched; see [Async tool jobs](#async-tool-jobs-invokeasync) |
| `executa_error` | Executa returned a non-zero error |
| `tool_timeout` | `tools.invoke` exceeded the per-call `timeoutMs` (clamped by `InvokeTimeoutPolicy`); host emitted a best-effort cancel on `matrix.cancel.{client_id}` |
| `subcall_timeout` | A reverse-RPC subcall (storage / image / upload) timed out while the outer `tools.invoke` was still alive; `details.subcall` names the channel |
| `bundle_not_ready` | Returned by `open_view` if the target version's bundle is still `draft` |
| `rate_limited` | Too many in-flight RPCs (per-window cap) |
| `state_too_large` | `storage.set` / runtime_state would exceed 256 KB |
| `not_implemented` | Method exists in the contract but is still a stub |
| `share_not_declared` | `share.*` without `ui.host_api.share: true` in the manifest |
| `conversation_not_declared` | `conversation.*` without `ui.host_api.conversation: true` in the manifest |
| `peers_not_declared` | `peers.*` without `ui.host_api.peers: true` in the manifest |
| `terminal_not_declared` | `terminal.*` without `ui.host_api.terminal: true` in the manifest |
| `preview_not_declared` | `preview.*` without `ui.host_api.preview: true` in the manifest |
| `forbidden` | `peers.*`: reading or writing a channel the caller has not joined |
| `channel_unavailable` | `peers.*`: either side of the channel has blocked the other |
| `payload_too_large` | `peers.*`: an event `body` over 64 KB, a published key over 4 KB, or an attachment over 20 MiB |
| `share_invalid_entry` | `share.publish` `entry` not in `paths`, or not `text/html` |
| `share_type_not_allowed` | `share.publish` file (or thumbnail) content type outside the [whitelist](/developers/apps/app-public-share#limits) |
| `share_limit_exceeded` | Snapshot over 100 MB / 200 files / 50 MB per file, or more than 20 active publications per app |
| `share_quota_exceeded` | Snapshot bytes would exceed your APS storage quota |
| `share_rate_limited` | More than 10 `share.publish` calls per hour |
| `share_not_found` | Unknown / foreign / revoked `pub_id`, or a `paths` entry that is not a finalized object |
| `internal_error` | Unhandled server exception (logged) |

For the LLM-facing side of the same surface (`open_app_view` etc.), see [App UI LLM Integration](/developers/apps/app-ui-llm).
