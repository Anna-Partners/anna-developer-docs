---
title: "Port Preview"
description: "Show a web server running on localhost of the user's own Agent — a dev server, a dashboard — inside your App, with the preview.* Host API."
section: apps
slug: app-ui-preview
order: 15
updated: 2026-12-23
estimated_minutes: 9
category: "App UI"
---

The `preview.*` Host API takes an **HTTP server listening on `localhost:<port>` of the user's own Agent** — their computer, or their Cloud Agent — and serves it to the user's own browser under its own HTTPS address. Your App puts that address in an `<iframe>`, or opens it in a new tab.

What you get:

- **It works wherever the Agent is.** The Agent connects out to the platform's preview gateway, so a local Agent behind a home router and a Cloud Agent with no public address behave the same.
- **The server does not know it is being previewed.** It sees requests for `localhost:<port>`; redirects and cookies are translated on the way back. Hot reload works: WebSockets and streaming responses are carried too.
- **Private by default.** Only the user who opened a preview can load it. The address is not a secret and not a share link — without that user's browser session it shows nothing.
- **A stable address per port.** The same port on the same Agent always gets the same address, so a page's `localStorage` and a dev server's reconnect logic survive closing and reopening.

`preview.*` is the right tool when a **person** looks at a page. To fetch a URL from code, use an [Executa](/developers/apps/host-api-vs-executa) on the Agent.

## Declare the capability

A preview exposes whatever that port serves, so `preview.*` is one of the eight [capability declarations](/developers/apps/app-manifest#capability-declarations):

```jsonc
{
  "schema": 4,
  "ui": {
    "bundle": { "format": "static-spa", "entry": "index.html", "external_origins": [] },
    "host_api": { "preview": true }
  }
}
```

Calls without the declaration fail with `preview_not_declared`. The App's detail page tells the user that the App can open local web servers on their Agent in the browser. It needs `@anna-ai/app-schema` ≥ 0.41.0 and `@anna-ai/cli` ≥ 0.1.75 to validate, and `@anna-ai/app-runtime` ≥ 0.34.0 in your bundle.

With the declaration, the host adds the preview addresses to your bundle's `frame-src`. You do not — and cannot — list them in `csp_overrides`.

A host page that was loaded before the platform gained the API has no `anna.preview`. Check once and ask the user to refresh the page:

```js
if (!anna.preview) showNotice("Refresh the page to use the preview.");
```

## Open a preview

```js
const p = await anna.preview.open({ port: 5173, path: "/" });
// { preview_id, port, origin, auth_url, state }
iframe.src = p.auth_url;
```

| field | meaning |
|---|---|
| `preview_id` | Identifies this preview in `list` and `close`. The same for the same Agent and port, every time |
| `origin` | The preview's HTTPS origin |
| `auth_url` | The address to load **now**: it signs this browser in and redirects to `path`. Single-use, valid for 60 seconds |
| `state` | `connected` — the Agent's tunnel is up. `connecting` — it is still being established; the page shows a notice and retries by itself |

- **Call `open` whenever you need a fresh `auth_url`** — to reload the frame, to open a new tab, after the browser session expired (12 hours). `open` is idempotent: it returns the same `preview_id` and `origin` and costs nothing extra.
- **Nothing has to be listening yet.** If the server starts a moment later, the user sees a notice page that refreshes every two seconds until it does.
- **A container counts.** A port published by Docker on the Agent (`docker run -p 5173:5173 …`) is a server on `localhost:<port>` like any other. On a Cloud Agent (Anna Agent **1.1.0-beta.63** or later) the Docker daemon is started with `docker-up` ([what a Cloud Agent has](/developers/apps/app-ui-terminal#what-a-cloud-agent-has)).
- **`clientId`** picks the Agent. Leave it out to use the Agent that runs your App's Executas — the right choice when an Executa of yours started the server. Pass `anna.terminal.targets()`' `default_client_id`, or the id an Executa reported, to be explicit.
- **`open` wakes a sleeping Cloud Agent.** While it boots, the call fails with `agent_waking` and `details.retry_after_ms`; retry until it succeeds. A Cloud Agent that cannot be woken — the user is out of credits, the machine is being moved to another host, or its host has no room for it — is not woken and keeps answering `agent_waking`, so bound the retries ([what a Cloud Agent has](/developers/apps/app-ui-terminal#what-a-cloud-agent-has)).
- **`path`** starts with `/` (default `/`, at most 2048 characters) and may carry a query string.

To open the preview in a new browser tab, get a new `auth_url` for it:

```js
button.onclick = async () => {
  const tab = window.open("about:blank");            // inside the click, or the browser blocks it
  const { auth_url } = await anna.preview.open({ port: 5173 });
  tab.location.href = auth_url;
};
```

## Keep it alive while it is watched

```js
const timer = setInterval(async () => {
  const { state, previews } = await anna.preview.list();
  // state: the Agent — "online" | "asleep" | "waking" | "offline"
  // previews: [{ preview_id, port, origin, state, last_active_at }]
}, 60_000);
```

Call `list` about once a minute **while the preview is visible**, and stop when it is not. It does two things:

- It tells the platform that someone is watching. A Cloud Agent stays awake while a preview on it served a request within the last minute **and** an App asked about it recently — for up to 24 hours after the last `open` or `list`. A preview nobody watches does not keep the Agent awake.
- It tells you what to show. A preview's `state` is `connected`, `connecting` or `expired`; an `expired` preview, or one missing from the list while the Agent is `online`, comes back with `open`.

`list` never wakes a Cloud Agent: for a sleeping one it answers `{ state: "asleep", previews: [] }`. When a Cloud Agent is suspended the server process on it is frozen, not stopped; after the next `open` the page is served again from where it was. A machine with more than 4 GB of memory is shut down when it sleeps instead: the server process ends and has to be started again after the next `open` ([what a Cloud Agent has](/developers/apps/app-ui-terminal#what-a-cloud-agent-has)).

```js
await anna.preview.close({ previewId: p.preview_id });   // one preview
await anna.preview.close();                               // every preview on the Agent
```

Closing is optional. Previews exist only in the Agent's memory and end when the Agent process restarts.

## What the server sees

The Agent connects to `127.0.0.1:<port>`, then to `[::1]:<port>` if that is refused, and makes the request look local:

| direction | header | what happens |
|---|---|---|
| request | `Host` | set to `localhost:<port>` |
| request | `Origin`, `Referer` | the preview origin is replaced by `http://localhost:<port>` |
| request | `X-Forwarded-Host`, `X-Forwarded-Proto` | the preview's host name and `https` |
| response | `Location` | `http://localhost:<port>` or `http://127.0.0.1:<port>` at the start is replaced by the preview origin |
| response | `Set-Cookie` | the `Domain` attribute is removed; everything else is kept |

Bodies are never modified, in either direction, and are not decompressed.

## Known limits

- **Absolute `http://localhost:<port>/…` URLs written into a page are not rewritten.** Dev servers generate relative URLs by default; a page that hard-codes its own origin breaks in a preview.
- **A server that forbids framing cannot be embedded.** `X-Frame-Options` and `frame-ancestors` are the server's own and are passed through. Offer "open in a new tab".
- **Third-party cookies.** In an iframe the preview is a third party to the dashboard. The session cookie is partitioned (CHIPS); a browser that blocks it shows "open this preview from Anna again" inside the frame. A new tab always works.
- **Ports 1024–65535**, excluding the Agent's own port. At most **16 previews per Agent**, and 256 requests in flight per preview.
- **HTTP only.** The Agent speaks plain HTTP and WebSocket to the port. A server that only accepts TLS on `localhost` cannot be previewed.
- **Timeouts**: 120 seconds for response headers, and 300 seconds without a byte in either direction. There is no size limit on bodies.
- The address is reachable only through `auth_url`. Opening `origin` directly in a browser that has not been signed in shows a notice, and never wakes a Cloud Agent.

(Hosts before 1.1.0-beta.272 had a sandbox mode, and `preview.open` failed with `preview_sandbox_enabled` while the user had it on. Sandbox mode no longer exists. A Local Agent of version 1.1.0-beta.65 or earlier that was running with it on answers `agent_outdated` until the user restarts or updates that Agent.)

## Security

- **Declare it only if you need it.** A preview shows the user whatever a local port serves — including admin consoles and databases with a web UI. Users see the declaration before they install.
- **Open what the user expects.** Preview a port your own Executa started, or one the user typed. Do not scan ports.
- **The previewed page is not your App.** It runs on its own origin: it cannot read your App's storage or call the Host API, and your App cannot read it. Treat anything it sends with `postMessage` as untrusted.
- **Only the opener can see it.** Every request is checked against a browser session that only `auth_url` creates, and `auth_url` is only ever returned to the user who owns the Agent. Never show `auth_url` to anyone or store it.
- The traffic goes browser → preview gateway → Agent. It does not pass through the platform's application servers and is not stored. The platform records that a preview was opened or closed, by which App and on which Agent — not what was served.

## Local development

`anna-app dev` answers every `preview.*` call with `not_implemented`: the harness has no Agent and no gateway. On your own machine the browser and the dev server are on the same host, so fall back to the port itself:

```js
async function previewUrl(port, path = "/") {
  try {
    return (await anna.preview.open({ port, path })).auth_url;
  } catch (err) {
    if (err.code === "not_implemented") return `http://localhost:${port}${path}`;
    throw err;
  }
}
```

Test the real thing with a [draft install](/developers/apps/app-versioning) on the platform. See [Local Development](/developers/apps/local-dev).

## Errors

| code | when |
|---|---|
| `preview_not_declared` | The manifest does not set `ui.host_api.preview: true` |
| `preview_disabled` | The preview is switched off, or not set up, on this platform |
| `port_forbidden` | The port is outside 1024–65535, or is the Agent's own |
| `preview_limit` | The Agent already has 16 previews. Close one |
| `agent_outdated` | The Agent is too old to provide previews |
| `agent_waking` | A Cloud Agent is still starting. Retry after `details.retry_after_ms`. Also the answer while the user is out of credits and the Agent cannot start |
| `agent_offline` | The Agent is not online. `close` never wakes a Cloud Agent and answers this for a sleeping one |
| `agent_error` | The Agent failed in a way that has no code of its own |
| `not_found` | `clientId` is not one of the user's Agents, or there is no such `preview_id` |
| `invalid_arg` | Missing or malformed argument |
