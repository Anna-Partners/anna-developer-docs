---
title: "Interactive Terminal"
description: "Open real shell sessions on the user's own Agent — full-screen programs, job control, sessions that survive reloads — with the terminal.* Host API."
section: apps
slug: app-ui-terminal
order: 15
updated: 2026-12-29
estimated_minutes: 12
category: "App UI"
---

The `terminal.*` Host API gives your App a **pseudo-terminal on the user's own Agent** — their computer, or their Cloud Agent. A session is a login shell, so `vim`, `htop`, `tmux`, `ssh`, tab completion and Ctrl-C behave as they do in a desktop terminal. Your App supplies the terminal emulator (for example [xterm.js](https://xtermjs.org/)); the platform supplies the session and carries the bytes.

What you get:

- **Sessions that outlive the page.** A session belongs to the Agent. Reloading, closing the window, losing the network, or a Cloud Agent going to sleep and waking leaves the shell and everything running in it untouched; you attach again and get the screen back.
- **Lossless output with backpressure.** `cat` of a huge file does not drop bytes and does not run away from the screen, and Ctrl-C lands immediately.
- **A direct path.** Keystrokes and output travel between the browser and the Agent over the realtime channel. They do not pass through the platform's application servers and are not stored by the platform.

`terminal.*` is the right tool when a **person** types. To run one command and read its result from code, use an [Executa](/developers/apps/host-api-vs-executa) or the `exec_*` tools of an [agent session](/developers/apps/llm-and-agent).

## Declare the capability

A terminal can do anything the user can do on that machine, so `terminal.*` is one of the eight [capability declarations](/developers/apps/app-manifest#capability-declarations):

```jsonc
{
  "schema": 4,
  "ui": {
    "bundle": { "format": "static-spa", "entry": "index.html", "external_origins": [] },
    "host_api": { "terminal": true }
  }
}
```

Calls without the declaration fail with `terminal_not_declared`. The App's detail page tells the user that the App opens a command-line terminal on their Agent with full shell access. It needs `@anna-ai/app-schema` ≥ 0.40.0 and `@anna-ai/cli` ≥ 0.1.73 to validate, and `@anna-ai/app-runtime` ≥ 0.33.0 in your bundle.

Not every host can run a terminal. Probe once at startup and hide the feature when it is not there:

```js
import { AnnaAppRuntime } from "/static/anna-apps/_sdk/latest/index.js";

const anna = await AnnaAppRuntime.connect();

let targets = null;
try {
  targets = await anna.terminal.targets();
} catch (err) {
  const absent = ["not_supported", "not_implemented", "unknown_method", "terminal_disabled", "terminal_not_declared"];
  if (!absent.includes(err.code)) throw err;
}
```

| code | host |
|---|---|
| `not_supported` | A host that has no terminal (the mobile shell), or a platform without the realtime channel |
| `not_implemented` | `anna-app dev`, which has no Agent to connect to |
| `unknown_method` | A platform older than dispatcher 0.39.0 |
| `terminal_disabled` | The platform has switched the terminal off |

## Pick an Agent

```js
const { agents, default_client_id } = await anna.terminal.targets();
```

```ts
type Target = {
  client_id: string;
  name: string;
  kind: "local" | "cloud";
  state: "online" | "asleep" | "waking" | "offline";
  os: string | null;             // as the Agent reports it: "Darwin" | "Linux" | "Windows"
  available: boolean;
  reason: "agent_outdated" | "disabled" | "acl" | null;
};
```

`available: false` means a session cannot be opened there, and `reason` says why:

| reason | meaning |
|---|---|
| `agent_outdated` | The Agent is too old to provide a terminal. The user has to update it |
| `disabled` | The terminal is switched off on that Agent, or its platform has no pseudo-terminal |
| `acl` | The Agent has not picked up its terminal permission yet. This clears by itself shortly after the Agent comes online — ask again in a few seconds |

`targets` never wakes a Cloud Agent. An `asleep` Cloud Agent is a valid target: `open` wakes it.

`default_client_id` is [the window's Agent](/developers/apps/app-ui-sdk#the-windows-agent): the one the user picked with **Open with**, otherwise their default Agent.

(Hosts before 1.1.0-beta.272 had a sandbox mode that refused shell sessions: `targets` also returned `sandbox_enabled`, `reason` could be `sandbox`, and `open` / `attach` failed with `terminal_sandbox_enabled`. Sandbox mode no longer exists. A Local Agent of version 1.1.0-beta.65 or earlier that was running with it on is reported as `agent_outdated` until the user restarts or updates that Agent.)

## Open a session

`open` resolves to a `TerminalSession`. Wire it to your emulator in both directions:

```js
import { Terminal } from "@xterm/xterm";

const term = new Terminal();
term.open(document.getElementById("terminal"));

const session = await anna.terminal.open({
  clientId: default_client_id,
  cols: term.cols,
  rows: term.rows,
});

session.on("data", (bytes, reset) => {
  if (reset) term.write("\x18\x1bc");                     // see "Replays"
  term.write(bytes, () => session.ack(bytes.byteLength)); // see "Flow control"
});
session.on("exit", ({ code, signal }) => { /* the shell ended */ });
session.on("state", ({ state, reason }) => { /* see "Connection states" */ });

term.onData((text) => session.write(text));
term.onBinary((s) => session.write(Uint8Array.from(s, (c) => c.charCodeAt(0))));
term.onResize(({ cols, rows }) => session.resize(cols, rows));
```

| call | result |
|---|---|
| `anna.terminal.targets()` | `{ agents: Target[], default_client_id }` |
| `anna.terminal.list({ clientId })` | `{ state, sessions: SessionInfo[] }`. `sessions` is empty unless `state` is `"online"`. Never wakes a Cloud Agent |
| `anna.terminal.open({ clientId, cols, rows, cwd? })` | `TerminalSession`. `session.info` is `{ sid, shell, cwd, pid, cols, rows, os, conpty_build?, created_at }` |
| `anna.terminal.attach({ clientId, sid, cols, rows })` | `TerminalSession`. `session.info` is `{ base_offset, end_offset, reset, exited, exit_code?, cols, rows, os }` |
| `anna.terminal.close({ clientId, sid? })` | `{ closed }` — the number of sessions ended. Without `sid`, every session on that Agent |
| `anna.terminal.onSessions(fn)` | An unsubscribe function. `fn({ client_id, state, sessions })` runs about once a minute for each Agent the window has a session on |

```ts
type SessionInfo = {
  sid: string;
  window_uuid: string | null;    // the window that opened it
  cwd: string;
  shell: string;
  cols: number;
  rows: number;
  created_at: number;            // epoch milliseconds
  viewer: "live" | "parked";     // "parked": nobody is attached
  busy: boolean;                 // a foreground program other than the shell is running
  exited: boolean;
  exit_code?: number;
};
```

A `TerminalSession`:

| member | |
|---|---|
| `sid`, `clientId`, `info`, `state` | Identity, the result of `open` / `attach`, and the current [connection state](#connection-states) |
| `on(event, fn)` | Subscribes to `"data"`, `"exit"` or `"state"`; returns an unsubscribe function |
| `write(data)` | Sends input. A string is sent as UTF-8; a `Uint8Array` is sent as is |
| `resize(cols, rows)` | Resizes the pseudo-terminal |
| `ack(bytes)` | Reports output as consumed — see [Flow control](#flow-control) |
| `detach()` | Leaves the session. It keeps running on the Agent |
| `close()` | Ends the session and every process in it |

The shell is the user's login shell, started in `cwd` when that is a directory and in the Agent's workspace directory otherwise. `TERM` is `xterm-256color`. `cols` is clamped to 2–500 and `rows` to 1–200.

`open` and `attach` wake a suspended Cloud Agent before they return, which can take most of a minute; the SDK waits up to 120 seconds for them. If the Agent is still starting, they fail with `agent_waking` — wait a few seconds and call again.

Some Cloud Agents cannot be woken although nothing is wrong with them: the user is [out of credits](#what-a-cloud-agent-has), the machine is being moved to another host, or its host has no room for it right now (the last two from host **1.1.0-beta.273**). Such a machine is not woken. `open` and `attach` keep failing with `agent_waking` for as long as that lasts, and `targets` keeps reporting the Agent as `asleep` — `offline` while it is being moved. The host shows the user a notice that says which it is when the App opens, so give up after a bounded number of attempts instead of retrying forever.

## Flow control

Call `session.ack(n)` when your emulator has **parsed** `n` bytes — with xterm.js, in the callback of `term.write`, as above. Not when the bytes arrive.

The Agent stops reading from the pseudo-terminal once 512 KiB of output is unacknowledged, which in turn blocks the program that is writing. That is what keeps a fast producer from outrunning the screen. Two consequences:

- A session whose App never calls `ack` stalls after 512 KiB.
- Acknowledging on arrival defeats the mechanism: output piles up inside the emulator and Ctrl-C appears to do nothing until it has all been drawn.

`ack` calls are cheap; the SDK batches them.

## Replays

When `reset` is `true`, the bytes that follow redraw the session **from a clean terminal**. It happens after `attach`, and whenever the browser fell too far behind to continue where it was. The Agent keeps the most recent 2 MiB of output for this, and makes a program that is using the full screen (`vim`, `htop`) repaint itself.

Reset your emulator **in the stream**, by writing the reset sequence ahead of the bytes: `"\x18\x1bc"` cancels any half-received escape sequence and resets the terminal. Do not call `term.reset()` instead — it takes effect immediately, ahead of output the emulator has queued but not parsed yet, and that stale output is then drawn onto the fresh screen.

## Reattach

A session ends when its shell exits, when someone calls `close`, or when the Agent process restarts. Nothing else ends it.

To bring sessions back after a reload, remember their `sid` and `clientId` (for example with `anna.storage`), then on startup:

```js
const { state, sessions } = await anna.terminal.list({ clientId });
const alive = state === "online" && sessions.some((s) => s.sid === savedSid);

if (alive || state === "asleep") {
  const session = await anna.terminal.attach({ clientId, sid: savedSid, cols: term.cols, rows: term.rows });
  // wire it exactly like a session from open(); the first "data" event has reset = true
}
```

- `attach` **takes the session over**. A session has one viewer at a time: the window that was attached before — another tab, another browser, another device — receives `state: "superseded"`.
- `attach` fails with `session_not_found` when the session is gone. After a Cloud Agent wakes, that is the normal outcome if the machine was shut down or rebuilt rather than frozen — which is how a machine with more than 4 GB of memory [goes to sleep](#what-a-cloud-agent-has).
- An Agent keeps up to 16 sessions. Sessions nobody has attached to for 72 hours are ended, and at most 10 can be opened per minute; past either limit `open` fails with `session_limit`.
- Use `list` to show the user what is still running. A session left behind by a closed window keeps consuming the user's machine until somebody ends it.

## Connection states

`session.on("state", …)` reports the link between this window and the session:

| state | meaning | what to do |
|---|---|---|
| `live` | Connected | — |
| `reconnecting` | The browser lost the realtime channel, or the Agent stopped answering | Nothing. It returns to `live` by itself and missed output is redelivered |
| `asleep` | The Cloud Agent went to sleep. The session is frozen with it, or — on a machine with more than 4 GB of memory — ended with it | Call `attach` when the user comes back; it wakes the Agent, and fails with `session_not_found` if the session did not survive |
| `offline` | The local Agent went offline | Nothing. It returns to `live` when the Agent does, if the Agent process did not restart |
| `superseded` | Another window attached to the session | Offer to take it back with `attach` |
| `ended` | The session no longer exists. `reason` is `"agent_restarted"` or `"closed"` | Discard the `TerminalSession` |

After `superseded` and `ended` the `TerminalSession` delivers nothing more. Input written during `reconnecting` is delivered, in order, when the link returns. Input written in any other state that is not `live` is dropped — stop accepting keystrokes there, so nothing is typed blind into a shell that reappears later.

A Cloud Agent stays awake while a session on it is running a foreground program — a build, an `ssh` connection — or received input within the last minute. That holds for up to 24 hours after a window last had the terminal open; a shell sitting at its prompt does not keep the Agent awake.

## What a Cloud Agent has

A Cloud Agent is a Linux machine of the user's own. A shell there runs as `agent`, and `sudo` needs no password. The session's home directory is on the persistent volume. The rest of the root filesystem — `apt` packages, `/etc` — stays until the machine is upgraded or reconfigured, and is then reset; a user who wants those changes back afterwards puts the commands in `~/.config/anna/boot.sh`, which runs at every boot. (Before host **1.1.0-beta.273** it was reset whenever the machine restarted or went to sleep without being frozen.)

From host **1.1.0-beta.259** a running Cloud Agent uses the user's credits. It goes to sleep when it has been idle — after 2 hours by default; the user can set it from 5 minutes to never — and when the credits run out. Nothing is deleted in either case, but a machine that is out of credits stays asleep until the user has credits again.

From host **1.1.0-beta.273** the user can give the machine up to 16 dedicated vCPUs and 128 GB of memory. How a machine sleeps depends on its memory: with up to 4 GB it is frozen, and every program on it carries on when it wakes; with more it is shut down, so the programs running on it — terminal sessions included — end, while files and installed system packages stay.

**Docker** is installed from Anna Agent **1.1.0-beta.63** — the Engine, Buildx and Compose — but its daemon does not start with the machine. `docker-up` starts it and is safe to run again; a user who wants it after every restart puts `docker-up` in `~/.config/anna/boot.sh`.

- Images, containers and volumes are kept on the persistent volume (`/data/docker`). They survive a restart and an image upgrade, and they count against the volume's capacity.
- A port a container publishes (`docker run -p 3000:3000 …`) listens on `localhost` of the Agent, where [`preview.*`](/developers/apps/app-ui-preview) can serve it.
- Containers do not keep a Cloud Agent awake. They are frozen with the machine when it sleeps and carry on when it wakes; on a machine with more than 4 GB of memory they stop with it instead.

A local Agent has whatever its user installed.

## Security

- **Declare it only if you need it.** A terminal is unrestricted access to the user's machine with the user's own privileges. Users see the declaration before they install.
- **Never write to a session on your own initiative.** `session.write` types into the user's shell. Send what the user typed or pasted and nothing else; text from a model, a file or the network must go through an explicit user action. Treat a multi-line paste as something to confirm.
- **Output is untrusted.** Give it to a terminal emulator and nowhere else. Do not interpret it as HTML, and be deliberate about emulator features that act on output — hyperlinks, clipboard writes (OSC 52), window-title changes.
- **Sessions are private to the user, not to your App.** `list` returns every terminal session on the Agent, including ones opened by other Apps the user installed, and `attach` can take them over.
- Your iframe holds no credential and opens no connection. The host page relays the bytes for it.
- The platform records that a session was opened, attached or closed, by which App and on which Agent. It does not record what was typed or printed.

## Local development

`anna-app dev` answers every `terminal.*` call with `not_implemented`: the harness has no Agent and no realtime channel. Put the calls behind an interface of your own and develop the UI against a fake session, then test the real thing with a [draft install](/developers/apps/app-versioning) on the platform.

See [Local Development](/developers/apps/local-dev).

## Errors

| code | when |
|---|---|
| `terminal_not_declared` | The manifest does not set `ui.host_api.terminal: true` |
| `terminal_disabled` | The terminal is switched off on this platform |
| `agent_outdated` | The Agent is too old to provide a terminal |
| `terminal_unavailable` | The Agent cannot provide a terminal. `details.reason` says why |
| `agent_waking` | A Cloud Agent is still starting. Retry after a few seconds. Also the answer while the user is out of credits and the Agent cannot start |
| `agent_offline` | The Agent is not online. `close` never wakes a Cloud Agent and answers this for a sleeping one |
| `session_not_found` | No such session — it ended, or the Agent restarted |
| `session_limit` | Too many sessions on the Agent (`details.reason: "count"`) or too many opened within a minute (`"rate"`) |
| `agent_error` | The Agent failed to start or reach the session, for example because the shell could not be launched. `details.agent_code` carries its code |
| `network` | The realtime channel is reconnecting. Retry shortly |
| `not_found` | `clientId` is not one of the user's Agents |
| `invalid_arg` | Missing or malformed argument |
| `not_supported` | This host has no terminal (the mobile shell), or the platform has no realtime channel |
