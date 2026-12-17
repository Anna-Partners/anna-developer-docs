---
title: "App UI Bundle Pipeline"
description: "How the static SPA bundle of a schema ≥ 2 Anna App is uploaded, stored and served: limits, anna-app apps push, and the HTTP endpoints behind it."
section: apps
slug: app-ui-bundle
order: 11
updated: 2026-12-17
estimated_minutes: 6
category: "App UI"
---

A `schema ≥ 2` Anna App ships a **bundle** — the static assets your iframe loads. This page covers how a bundle gets onto the platform and how it is served.

A bundle is a **file tree**: a list of `path → content hash`. The bytes are stored once per app under their sha256, so a file that did not change between two pushes or two versions is neither uploaded nor stored again. Your working draft and each version you cut simply point at a file tree; a version is immutable once cut.

Assets are served at `GET /anna-apps/{handle}/{slug}/{version}/{path}` with per-bundle CSP and `Cache-Control: public, max-age=31536000, immutable`.

## Limits

| Limit | Value |
|---|---|
| Total bundle size | **1 GiB** |
| Per-file size | **50 MiB** |
| File count | **20,000** |
| Storage per developer | **10 GiB** of unique bytes across all your apps and versions |
| Path safety | Relative, at most 500 characters, no `..` segment, no `\`, no leading `/` |

The file count is a bound on the size of the bundle's file list, not on storage — an app with thousands of small files (one preview image and one reference page per slide, say) does not need to pack them together. Storage is what the byte quota measures, and it counts each distinct file once no matter how many versions contain it.

`anna-app apps push` checks the size, file-count and per-file limits, and that the entry file exists, before it writes anything to the platform — a bundle over a limit leaves your working draft as it was.

Allowed `content_type` values:

```
text/html, text/css, text/javascript, application/javascript
application/json, application/manifest+json, application/wasm
image/png, image/jpeg, image/svg+xml, image/webp, image/avif, image/x-icon
font/woff, font/woff2
text/plain, text/markdown
application/octet-stream
```

The CLI picks the type from the file extension and falls back to `application/octet-stream`.

## Uploading with the CLI

```bash
anna-app apps push          # upload the bundle and update the working draft
anna-app apps cut 1.2.0     # snapshot the working draft into an immutable version
```

`apps push` (CLI ≥ 0.1.77) does three things, in this order:

1. **Stage** — sends the file tree (paths, sizes, hashes; no content) and learns which files the platform does not have yet.
2. **Upload** — sends only those files, batched: at most 256 files or 64 MiB per request.
3. **Commit** — one request that updates the working draft *and* attaches the bundle to it.

Step 3 is the only step that changes your working draft. If a push stops anywhere before it — a limit check, your storage quota, a dropped connection — the draft is exactly what it was before, and running `apps push` again picks up where it left off: files that already arrived are not sent twice. A push whose files did not change uploads nothing.

`apps cut` then makes the new version point at the draft's bundle. It copies nothing, so it takes the same time for 20 files as for 20,000.

`apps push --no-bundle` updates the manifest and keeps the bundle already attached to the draft.

> **Versions.** Everything on this page is the platform's behavior from host **1.1.0-beta.262**, and `apps push` speaks it from CLI **0.1.77**. CLI versions before 0.1.77 use an older per-file upload that such a host no longer accepts: the upload fails with `410` and a message asking you to upgrade (`npm i -g @anna-ai/cli@latest`). Against a host older than 1.1.0-beta.262, CLI 0.1.77 stops before it changes anything and tells you to use `@anna-ai/cli@0.1.76`; such a host also keeps the earlier file-count limit of 2,000.

## The HTTP endpoints behind `apps push`

All under `/api/v1/developer/apps/{app_id}`, authenticated with your developer token (`apps:publish` scope).

### 1. Stage the file tree

```http
POST /api/v1/developer/apps/{app_id}/bundles
Content-Type: application/json

{
  "file_map": {
    "index.html":     { "sha256": "ab12…", "byte_size": 8421,  "content_type": "text/html" },
    "assets/app.js":  { "sha256": "cd34…", "byte_size": 92314, "content_type": "text/javascript" },
    "assets/app.css": { "sha256": "ef56…", "byte_size": 1244,  "content_type": "text/css" }
  }
}
```

```jsonc
{
  "digest": "9f0c…",          // identifies this file tree; pass it back in step 3
  "sealed": false,            // true ⇒ every byte is already stored, nothing to upload
  "file_count": 3,
  "total_size_bytes": 101979,
  "missing": ["cd34…"]        // sha256 of the files still to upload
}
```

Staging is idempotent: the same `file_map` always yields the same `digest`. Treat `digest` as an opaque token — it is computed by the platform; do not derive it yourself. A `400` means a limit was exceeded, a path or content type is not allowed, or your storage quota would be exceeded.

### 2. Upload the missing files

```http
POST /api/v1/developer/apps/{app_id}/blobs
Content-Type: multipart/form-data
```

One file part named `blob` per file, **the part's filename being the sha256 of its bytes**. At most 256 parts and 64 MiB per request; send several requests for more.

```jsonc
{ "stored": 1, "already": 0 }
```

A request is all-or-nothing: if any part is not a file of a bundle you staged, or its size or hash does not match, the whole request fails with `400` and nothing from it is kept. Repeating a request is safe.

### 3. Commit

```http
PUT /api/v1/developer/apps/{app_id}/working
Content-Type: application/json

{ "manifest": { … }, "content_hash": "…", "bundle_digest": "9f0c…" }
```

```jsonc
{ "revision": 7, "content_hash": "…", "bundle_status": "ready", "bundle_digest": "9f0c…", "unchanged": false }
```

The draft's manifest and its bundle are written together. `400` if the bundle was not staged, some of its files have not been uploaded, or `manifest.ui.bundle.entry` is not one of its files — in each case the draft is left untouched.

`bundle_status` is `none` (no bundle), `ready`, or `stale` — `stale` means the draft's manifest was replaced without committing a bundle for it; `apps cut` refuses a `stale` draft until you push again.

## Uploading to a specific version (Developer Console)

The Developer Console's **Versions → Bundle** uploader, and scripts that create a version first, use three per-version endpoints instead. They store bytes the same way.

```http
POST /api/v1/developer/apps/{app_id}/versions/{version_id}/bundle/init
```

Body: the same `file_map`, plus `file_count`, `total_size_bytes` and `entry_path`. The response lists every file with `skip_upload` (`true` when the platform already has those bytes), a same-origin `proxy_upload_url`, and a presigned `put_url` (10-minute TTL) for the files that still need uploading.

Upload each file that is not `skip_upload`, either way:

- **Proxy upload** — `multipart/form-data` POST to `proxy_upload_url` with fields `relative_path` and `file`. Works from a browser without any storage CORS setup.
- **Direct PUT** to `put_url`, with `Content-Type` set to the value you declared.

```http
POST /api/v1/developer/apps/{app_id}/versions/{version_id}/bundle/finalize
```

Marks the bundle `bundle_ready`. It fails with `400` when files are still missing (the message says how many) or `manifest.ui.bundle.entry` is not in the bundle. Calling `bundle/init` again before finalizing replaces the pending upload; once `bundle_ready`, the version's bundle cannot be changed — ship a new version.

```http
GET /api/v1/developer/apps/{app_id}/versions/{version_id}/bundle
```

Returns the bundle's status, `file_count`, `total_size_bytes` and the list of `files` (`relative_path`, `sha256`, `byte_size`, `content_type`).

## Before a version can open

The platform refuses to open a window for a version whose bundle is not `bundle_ready`. A version cut from a pushed draft already is; publishing itself is unchanged — see [Publishing an app](/developers/apps/app-publish).

## How assets are served at runtime

```
GET /anna-apps/{handle}/{slug}/{version}/{relative_path}

Response headers:
  Content-Type: <declared>
  Content-Security-Policy: <built from manifest.ui.csp_overrides + external_origins>
  X-Content-Type-Options: nosniff
  Cross-Origin-Resource-Policy: same-origin
  Permissions-Policy: <every feature `()` unless granted by ui.browser_permissions
                       or implied by frame-src — e.g. microphone=(self), fullscreen=(self "https://www.youtube.com")>
  ETag: "<sha256>"
  Cache-Control: public, max-age=31536000, immutable
```

Two extra rules apply to the entry HTML:

- The runtime requires `Sec-Fetch-Dest: iframe` on requests for the entry HTML when the header is sent (modern browsers always send it). Direct top-level navigations to the bundle URL are rejected with `403 must_be_iframed`.
- The bundle URL embeds **no authentication** — the iframe uses query params `?wid=<window_uuid>&t=<jwt>` to bootstrap, then upgrades to `postMessage` RPC.
- `Permissions-Policy` denies every browser feature (`microphone`, `camera`, `fullscreen`, `screen-wake-lock`, …) unless `manifest.ui.browser_permissions` lists it or `csp_overrides["frame-src"]` implies it (playback features for the declared origins). The outer iframe `allow` attribute is generated from the same computation. See [App UI Browser Permissions](/developers/apps/app-ui-browser-permissions).

## Bundle origin

Where the platform has per-app origins enabled, each app's bundle is served from its own origin — `https://app-<app_id>.<apps-domain>` — instead of the Anna host. The browser's same-origin policy then separates your app from the host page and from every other app. Where it is not enabled, the bundle is served by the Anna host. **Write your app so it works in both**; the rules below are the ones that hold everywhere.

What you can rely on:

- Relative URLs inside the bundle (`./assets/app.js`, `./icon.svg`) and the SDK URL handed to you in the `sdk` query parameter resolve against the bundle's own origin and keep working unchanged.
- `'self'` in your CSP means the bundle's own origin. Browser storage (`localStorage`, IndexedDB) is your app's alone on a per-app origin.
- Everything that talks to the platform goes through the SDK over `postMessage`: Host API calls, streams, uploads, downloads, voice sessions.

What you must not rely on:

- **Calling Anna's REST API from the iframe.** A per-app origin serves only your bundle files and the SDK — no pages, no API — and the user's session cookie is never sent from it. Use the Host API.
- **Reaching the host page or another app.** `window.parent.document`, `window.top`, and other apps' frames are cross-origin.
- **Loading Anna's own static files by absolute path** (`/static/...`). They are not served on a per-app origin; ship what you need in the bundle.
- **Browser storage as durable storage.** `localStorage` / IndexedDB are per origin, so data written while the bundle was served by the Anna host is not visible once the app moves to its own origin, and nothing in them follows the user to another device. Persist with [`anna.storage`](/developers/apps/app-ui-host-api).
- **Cookies.** Your iframe is a third-party context, so browsers may block or partition `document.cookie`; do not keep state there.
- **Being embedded anywhere else.** `frame-ancestors` only allows the Anna host page.

## Local development tips

- Unchanged files cost nothing to re-publish, so prefer stable, content-hashed asset names from your bundler over repacking everything into a few large files.
- Each asset's `ETag` is its sha256, so browsers revalidate without downloading it again.
- Reuse the same `entry` filename across versions to keep deep-links (`#/route`) stable; the version is part of the URL anyway.
- If you must skip Anna and serve directly during local dev, point the `<iframe>` at your localhost — but you lose the per-bundle CSP guarantees and the SDK will refuse `connect()` because the JWT is bound to the deployed `version_id`.

Next: [App UI SDK](/developers/apps/app-ui-sdk).
