---
title: "Automations"
description: "Let the user have your App do something at a time they choose: declare actions in the manifest and handle a start that no window made."
section: apps
slug: app-automations
order: 15
updated: 2027-01-01
estimated_minutes: 9
category: "App UI"
---

With the **Automations** app, a user has another App do something later, or again and again: run a task in Code every weekday morning, ask Anna for the news before breakfast. Your App can be one of those Apps.

- **You declare what can be started** — the actions and their parameters — in your manifest. The form the user fills in, the checks, and what Anna knows when the user asks for an automation in a conversation are all made from that declaration.
- **You start what the user would have started by hand.** A run leaves an ordinary result in your App: a document, a thread, a report. There is no separate place for automated work.
- **You keep no schedule.** Time is kept on the user's Agent by the Automations app. The platform checks each start and hands it to your App.

It needs host **1.1.0-beta.290** or later, and `@anna-ai/app-schema` ≥ 0.42.0 and `@anna-ai/cli` ≥ 0.1.79 to validate. An older host rejects a manifest with `automations`. A parameter of type `model` needs host **1.1.0-beta.291**, `@anna-ai/app-schema` ≥ 0.43.0 and `@anna-ai/cli` ≥ 0.1.80.

## Declare the actions

`automations` is a top-level section of the [App manifest](/developers/apps/app-manifest):

```json sample=app-manifest
{
  "schema": 4,
  "required_executas": [{ "tool_id": "tool-yourhandle-reports-abcd1234" }],
  "automations": {
    "handler": "tool-yourhandle-reports-abcd1234",
    "actions": [
      {
        "name": "report",
        "title": { "en": "Write a report", "zh": "写一份报告" },
        "params": [
          { "name": "source_id", "type": "choice", "dynamic": true, "title": { "en": "Source", "zh": "数据源" } },
          { "name": "focus", "type": "text", "required": false, "title": { "en": "What to look at", "zh": "关注什么" } },
          {
            "name": "length",
            "type": "choice",
            "default": "short",
            "title": { "en": "Length", "zh": "篇幅" },
            "choices": [
              { "value": "short", "label": { "en": "One page", "zh": "一页" } },
              { "value": "full", "label": { "en": "In full", "zh": "完整" } }
            ]
          },
          { "name": "model", "type": "model", "required": false, "title": { "en": "Model", "zh": "模型" } }
        ]
      }
    ]
  }
}
```

| Field | Constraints |
|---|---|
| `handler` | The `tool_id` of an Executa in `required_executas` (or `bundled:<handle>`, which the CLI replaces on push), or `"conversation"` — see [Apps that only converse](#apps-that-only-converse) |
| `actions[]` | 1–8 actions |
| `actions[].name` | `^[a-z][a-z0-9_]{0,39}$`, unique in the App. Do not rename it: the user's automations refer to it |
| `actions[].title`, `description` | A text, or one text per language. The latter must have `en` |
| `actions[].params[]` | At most 12. **Every value is a string** |
| `params[].type` | `text`, `choice`, or `model` — see [Let the user choose a model](#let-the-user-choose-a-model) |
| `params[].choices` | The fixed choices of a `choice`, at most 50 |
| `params[].dynamic` | `true` when the choices of a `choice` are asked from your handler. Exactly one of `choices` and `dynamic` |
| `params[].required` | Defaults to `true`. A `model` must say `false` |
| `params[].default` | For a fixed `choice`, one of its values. A dynamic one has no default |

This section says what can be started **in your App**. It touches nobody else's data, so it is not a [capability declaration](/developers/apps/app-manifest#capability-declarations). Starting *other* Apps is one — see [Starting other Apps](#starting-other-apps).

### Let the user choose a model

An automation that runs every morning often does well with a cheaper model than the one the user works with. Add a parameter of type `model`, and the form offers the models this user can use, grouped by family, with what each costs:

- **You list no models.** The platform fills in the choices, so `choices`, `dynamic` and `default` are not allowed. An action has at most one `model` parameter. When your handler is an Executa, platform models that cannot call tools are left out (host **1.1.0-beta.292** or later).
- **It is always optional.** `"required": false` is mandatory: models are retired, and an automation must be able to go without one. When the user chooses nothing, the parameter is **not in `params`**; use the model your App would use anyway, and say in the action's `description` which one that is.
- **What you receive is the full name of the model**, such as `openai/gpt-6-luna`. Pass it as the first hint of [`agent/session.run`](/developers/tools/executa-agent#agentsessionrun-params) — a full name selects exactly that model:

```python
model = args["params"].get("model")
session.run(prompt, model_preferences={"hints": [{"name": model}]} if model else None)
```

- **It was usable a moment ago.** The platform checks the model before each start. When it is gone, the start fails with `model_unavailable` and your App is not called; no other model is used in its place.

Use the model for the work of this run only. Do not store it as your App's or the project's setting: the user chose it for the automation.

## Handle a start

Your Executa provides a tool named `_automation` with two parameters: `op` (string) and `args` (object). A tool whose name begins with an underscore is [not shown to the model](/developers/tools/executa-protocol#tool-definition); only the platform and your own window call it.

### `options` — the choices of a dynamic parameter

```json
{ "op": "options", "args": { "action": "report", "param": "source_id" } }
```

```json
{ "ok": true, "options": [{ "value": "sales", "label": "Sales" }] }
```

### `run` — start once

```json
{
  "op": "run",
  "args": {
    "action": "report",
    "params": { "source_id": "sales", "length": "short" },
    "run_id": "atm_3f9c2b:2027-01-05T01:00:00Z",
    "automation": { "id": "atm_3f9c2b", "name": "Monday sales report" }
  }
}
```

Three answers are possible:

| Answer | Meaning |
|---|---|
| `{"ok": true, "status": "started", "open": {…}}` | You have taken it on. `open` is what your window is opened with when the user opens this result: a JSON object of at most 2 KB |
| `{"ok": true, "status": "skipped", "reason": "busy"}` | Not this time, and that is not an error. Use it when the previous run of this automation has not finished: only your App knows |
| `{"ok": false, "error": {"code": "…", "message": "…"}}` | This cannot work, and trying again will not help — the source is gone, say. After three of these in a row the automation is paused |

### The rules

1. **Return at once.** `run` starts the work; it does not do it. Answer within 30 seconds and let the work go on outside the call, as a [backend-owned task](/developers/tools/executa-lifecycle#backend-owned-tasks).
2. **One `run_id`, one run.** The same start can arrive more than once: after a lost answer, a crash, an update. When you have already started that `run_id`, return the same `started` and the same `open`, and start nothing. Store the `run_id` with the work, on disk, *before* you answer.
3. **`ok: false` is final; a JSON-RPC error is not.** For a problem that may go away — a service that does not answer — return a JSON-RPC error. The start is tried again, with the same `run_id`, for an hour.
4. **Nobody is watching.** Do not wait for an answer to a question no one sees. If a step needs the user, leave the work in a state they can take up when they open it.

## A complete example

One file, standard library only. It writes a "report" that takes a few seconds, and obeys all four rules.

```python
#!/usr/bin/env python3
import hashlib
import json
import sys
import threading
import time
from pathlib import Path

HOME = Path.home() / ".example-reports"
SOURCES = {"sales": "Sales", "support": "Support"}
running: dict[str, str] = {}  # automation id -> report id, while it is written

MANIFEST = {
    "name": "example-reports",
    "version": "0.1.0",
    "description": "Writes reports, by hand or from an automation.",
    "tools": [
        {
            "name": "_automation",
            "description": "Internal interface for automations.",
            "timeout": 60,
            "parameters": [
                {"name": "op", "type": "string", "description": "options or run.", "required": True},
                {"name": "args", "type": "object", "description": "The operation's arguments.", "required": False},
            ],
        }
    ],
}


def save(report: dict) -> None:
    HOME.mkdir(parents=True, exist_ok=True)
    path = HOME / f"{report['id']}.json"
    partial = path.with_suffix(".tmp")
    partial.write_text(json.dumps(report))
    partial.replace(path)


def write(report: dict, automation_id: str) -> None:
    try:
        time.sleep(5)  # the real work
        save({**report, "state": "done", "text": f"All quiet in {report['source_id']}."})
    finally:
        running.pop(automation_id, None)


def run(args: dict) -> dict:
    automation_id, source_id = args["automation"]["id"], args["params"].get("source_id")
    # The name of the run is the name of the report: asked twice, found once.
    report_id = hashlib.sha256(args["run_id"].encode()).hexdigest()[:16]
    started = {"ok": True, "status": "started", "open": {"report_id": report_id}}

    path = HOME / f"{report_id}.json"
    if running.get(automation_id) == report_id:
        return started
    if path.exists() and json.loads(path.read_text())["state"] == "done":
        return started
    if automation_id in running:
        return {"ok": True, "status": "skipped", "reason": "busy"}
    if source_id not in SOURCES:
        return {"ok": False, "error": {"code": "not_found", "message": "That source no longer exists."}}

    report = {"id": report_id, "source_id": source_id, "state": "writing", "run_id": args["run_id"]}
    save(report)  # before the answer
    running[automation_id] = report_id
    threading.Thread(target=write, args=(report, automation_id), daemon=True).start()
    return started


def automation(op: str, args: dict) -> dict:
    if op == "options":
        return {"ok": True, "options": [{"value": k, "label": v} for k, v in SOURCES.items()]}
    if op == "run":
        return run(args)
    return {"ok": False, "error": {"code": "invalid_arg", "message": f"unknown operation {op!r}"}}


def handle(request: dict) -> dict:
    method, params = request.get("method"), request.get("params") or {}
    if method == "describe":
        return {"result": MANIFEST}
    if method == "invoke" and params.get("tool") == "_automation":
        arguments = params.get("arguments") or {}
        try:
            data = automation(arguments.get("op", ""), arguments.get("args") or {})
        except Exception as exc:  # may go away: the start is tried again
            return {"error": {"code": -32603, "message": str(exc)}}
        return {"result": {"success": True, "data": data}}
    return {"error": {"code": -32601, "message": f"Method not found: {method}"}}


for line in sys.stdin:
    if line.strip():
        request = json.loads(line)
        if "id" in request:
            print(json.dumps({"jsonrpc": "2.0", "id": request["id"], **handle(request)}), flush=True)
```

## Open the result

When the user opens a result, the host opens your default view with `open` as its entry payload, in a window on the Agent the run was made on:

```js
const anna = await AnnaAppRuntime.connect();
if (anna.entryPayload?.report_id) showReport(anna.entryPayload.report_id);
```

The payload stays with the window. After a reload it is still there, so do not let it override what the user has moved on to since. A `single_instance` view that is already open receives it as an [`entry_payload` event](/developers/apps/app-ui-sdk).

## Apps that only converse

An App whose work is a [durable conversation](/developers/apps/app-ui-conversation) needs no Executa for this. With `"handler": "conversation"` the platform creates the conversation — or goes on with the last one — and sends the message:

```json sample=app-manifest
{
  "schema": 4,
  "ui": {
    "bundle": { "format": "static-spa", "entry": "index.html", "external_origins": [] },
    "views": [{ "name": "main", "title": "Coach", "default": true }],
    "host_api": { "conversation": true }
  },
  "automations": {
    "handler": "conversation",
    "actions": [
      {
        "name": "message",
        "title": "Ask the coach",
        "params": [
          { "name": "prompt", "type": "text", "title": "Message" },
          {
            "name": "thread",
            "type": "choice",
            "default": "new",
            "title": "Conversation",
            "choices": [
              { "value": "new", "label": "A new one each time" },
              { "value": "last", "label": "Continue the last one" }
            ]
          }
        ]
      }
    ]
  }
}
```

- `ui.host_api.conversation` must be `true`.
- Each action has exactly one required `text` parameter named `prompt`, and may have a `choice` named `thread` with the values `new` and `last`, and a `model` named `model`, which the platform sets on the conversation. Nothing else.
- Your window is opened with `{"conversation": "<uuid>"}`.

## Starting other Apps

The Automations app has no private path. An App that starts actions of the user's **other** Apps declares `ui.host_api.automations: true`, a [capability declaration](/developers/apps/app-manifest#capability-declarations); its Executas then have four reverse RPCs. There is no Host API twin: the page asks its own Executa.

| Method | Arguments | Result |
|---|---|---|
| `automations/catalog` | — | `{ apps: [{ app_id, name, logo_url, needs_agent, unsupported_agents, actions }] }` — the installed Apps with an `automations` section. A `model` parameter arrives as a fixed `choice`, so you only ever see `text` and `choice`. From host **1.1.0-beta.292** each of its choices also has `model`: `{ name, provider, vision, multiplier }`, what the `label` says taken apart, to group and align by. `provider` is set, and `multiplier` is `null`, for a model that uses the user's own API key. Show the `label` when `model` is missing |
| `automations/options` | `app_id`, `action`, `param`, `agent_client_id` | `{ options }` |
| `automations/start` | `app_id`, `action`, `params`, `run_id`, `automation`, `agent_client_id?`, `previous?` | `{ status: "started", open }`, `{ status: "skipped", reason }` or `{ status: "failed", code, message, retriable }` |
| `automations/environment` | `agent_client_id` | The user's Agents, how long that Agent may be idle before it sleeps, and the user's credits |

- `agent_client_id` is the Agent the action runs on, and is required for an App whose handler is an Executa. A sleeping Cloud Agent is woken up, which can take longer than the 90 seconds a call may last: after a timeout, ask again with the same `run_id`.
- `previous` is the `open` of the last `started` of the same automation. A `conversation` handler needs it to go on with that conversation.
- Choose `run_id` from what makes the run unique — the automation and its planned time — never at random, or a retry becomes a second run.
- `skipped` with `no_credits` or `disabled` is not your App's fault: wait for the next time.
- Error `-32091` means the App does not declare the capability, or is no longer installed; `-32092` is everything else, with the platform's own code in `data.nexus_code`.

An Executa that keeps time should also say that it works when nobody calls it: see [Resident plugins](/developers/tools/executa-lifecycle#resident-plugins).

Every run uses the user's credits like the same work done by hand. Have the **user** turn an automation on, not the model: text from a web page or a file can ask for things too.

## Try it

`anna-app validate` checks the section. `anna-app dev` serves one App, and a start comes from the platform, so call the tool yourself as the platform would:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"invoke","params":{"tool":"_automation","arguments":{"op":"run","args":{"action":"report","params":{"source_id":"sales"},"run_id":"test:1","automation":{"id":"test","name":"Test"}}}}}' | python3 reports.py
```

Then send it twice in one session and check that the second answer is the first one.

## See also

- [Lifecycle & Capability Negotiation](/developers/tools/executa-lifecycle) — background execution and resident plugins.
- [App Manifest](/developers/apps/app-manifest)
- [Durable Conversations](/developers/apps/app-ui-conversation)
