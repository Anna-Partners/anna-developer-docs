---
title: "Cross-User Messaging"
description: "Let one user's copy of your App exchange opaque events with another user's copy — with consent, blocking and ordered delivery — using the peers.* Host API."
section: apps
slug: app-ui-peers
order: 15
updated: 2026-12-02
estimated_minutes: 10
category: "App UI"
---

The `peers.*` Host API lets your App running for one user exchange events with **the same App running for another user**. The platform stores and orders the events and tells the other side that something changed. It does not interpret them: an event body is opaque bytes, so your App decides what they mean — including whether they are encrypted before they leave the browser.

What you get:

- **Addressing** by platform username, exact match only. There is no search and no directory.
- **Consent.** A channel starts as an invitation. The invited user reads nothing until they accept.
- **Ordering and idempotency.** Events in a channel get a gapless sequence number, and a resend with the same `client_msg_id` is not stored twice.
- **Blocking and reporting**, enforced by the platform.
- **Attachments.** Each channel has opaque object storage for bytes too large for an event.

Every other Host API works on the installing user's own data. `peers.*` is the one that reaches other people.

## Declare the capability

Invitations and events reach users outside the installing user's account, so `peers.*` is one of the eight [capability declarations](/developers/apps/app-manifest#capability-declarations):

```jsonc
{
  "schema": 4,
  "ui": {
    "bundle": { "format": "static-spa", "entry": "index.html", "external_origins": [] },
    "host_api": { "peers": true }
  }
}
```

Calls without the declaration fail with `peers_not_declared`. The declaration needs `@anna-ai/app-schema` ≥ 0.37.0 and `@anna-ai/cli` ≥ 0.1.70 to validate, and `@anna-ai/app-runtime` ≥ 0.30.0 in your bundle. [Attachments](#attachments) (`peers.blob.*`) need dispatcher 0.38.0 and `@anna-ai/app-runtime` ≥ 0.31.0.

`peers.*` is enabled per deployment. A platform that has not enabled it answers every method with `not_implemented`, and a host older than dispatcher 0.37.0 answers `unknown_method`. Probe once at startup and hide your messaging UI when it is not there:

```js
import { AnnaAppRuntime } from "/static/anna-apps/_sdk/latest/index.js";

const anna = await AnnaAppRuntime.connect();

let me = null;
try {
  me = await anna.peers.me();          // { username, display_name, avatar_url, public, key_updated_at }
} catch (err) {
  if (!["not_implemented", "unknown_method", "peers_not_declared"].includes(err.code)) throw err;
}
```

## Isolation

Everything in `peers.*` belongs to **one App**. Channels, events, published keys and block lists created through your App are invisible to every other App, and a `channel_uuid` from another App answers `not_found`, exactly like one that does not exist. Two users have at most one direct channel per App.

## Methods

A `Member` and a `Channel`:

```ts
type Member = {
  username: string;
  display_name: string;          // the user's full name, or their username
  avatar_url: string | null;     // a picture the platform hosts itself, or null
  is_self: boolean;
  state: "invited" | "joined" | "declined" | "left";
  public: string | null;         // what that user published with keys.publish (base64), or null
  key_updated_at: string | null;
};

type Channel = {
  channel_uuid: string;
  kind: "direct";
  state: Member["state"];        // your own membership state
  members: Member[];             // you first
  invited_by: string | null;     // username of whoever invited you
  last_seq: number;              // highest sequence number assigned so far
  last_event_at: string | null;
  created_at: string;
  blocked_by_me: boolean;
};
```

| method | args | result |
|---|---|---|
| `peers.me` | `{}` | `{ username, display_name, avatar_url, public, key_updated_at }` — how other users address the caller, and what the caller has published |
| `peers.lookup` | `{ username }` | The same shape for another user. **Exact match** (a leading `@` is ignored). A user who does not exist, is deactivated, or has blocked the caller answers `not_found` |
| `peers.keys.publish` | `{ public }` | `{ key_updated_at }` — stores up to 4 KB of base64 bytes that every counterpart can read as `Member.public`. Overwrites the previous value and sends a `channel` hint to the caller's counterparts |
| `peers.channel.open` | `{ username }` | `Channel`. Idempotent. Creates the channel if needed: the caller is `joined`, the other user `invited`. Opening a channel you were invited to accepts the invitation; a counterpart who declined or left is invited again |
| `peers.channel.list` | `{}` | `{ channels: Channel[] }` — channels where the caller is `invited` or `joined`, most recently active first |
| `peers.channel.respond` | `{ channel_uuid, accept }` | `Channel` — answers a pending invitation with `joined` or `declined` |
| `peers.channel.leave` | `{ channel_uuid }` | `{ left: true }`. When nobody is left in the channel, the channel and its events are deleted |
| `peers.channel.append` | `{ channel_uuid, client_msg_id, body }` | `{ seq, created_at }`. The caller must be `joined` |
| `peers.channel.read` | `{ channel_uuid, after_seq?, before_seq?, limit? }` | `{ events: Event[], last_seq }`. The caller must be `joined` |
| `peers.block` | `{ username, blocked }` | `{ blocked }`. Idempotent |
| `peers.report` | `{ channel_uuid, reason, evidence? }` | `{ reported: true }` — files a report for the platform's moderators |
| `peers.blob.create` | `{ channel_uuid, size }` | `{ blob_id, put_url, headers, expires_at }` — an upload address for one attachment. The caller must be `joined`. See [Attachments](#attachments) |
| `peers.blob.url` | `{ channel_uuid, blob_id }` | `{ get_url, expires_at }` — a download address for one attachment. The caller must be `joined` |

`avatar_url` is only ever an address on the platform's own CDN. A user whose picture still lives with a sign-in provider has `null` until they next sign in, so showing an avatar never makes the viewer's browser contact a third party. Fall back to an initial. To display it, your bundle's CSP needs `img-src https:` (or the CDN origin) in [`csp_overrides`](/developers/apps/app-ui-manifest).

### Writing events

```js
const sent = await anna.peers.channel.append({
  channel_uuid,
  client_msg_id: crypto.randomUUID(),
  body: btoa("any bytes you like"),
});
// sent = { seq: 12, created_at: "2026-12-01T08:00:00.000Z" }
```

- `body` is **standard base64 with padding**, at most 64 KB after decoding (`payload_too_large` above that). The platform stores the bytes and never parses them.
- `client_msg_id` is 8–36 characters of `[A-Za-z0-9_-]`; a UUID fits. Sending the same id again in the same channel returns the first result and stores nothing — generate the id once per message and reuse it on every retry.
- `seq` starts at 1 and increases by exactly 1 per event in the channel, across both members.

### Reading events

```ts
type Event = {
  seq: number;
  sender_username: string;
  is_self: boolean;
  client_msg_id: string;
  body: string;                  // base64
  created_at: string;
};
```

`peers.channel.read` always returns one page **in ascending `seq` order**:

| args | page |
|---|---|
| `{ after_seq: n }` | The events after `n`, oldest first — use it to catch up |
| `{ before_seq: n }` | The page just before `n` — use it to scroll back |
| neither | The newest page |

`limit` is 1–200 (default 50). Passing both `after_seq` and `before_seq` is `invalid_arg`. Compare the last `seq` you hold with `last_seq` to know whether to read again.

## Attachments

An event body is capped at 64 KB. For anything larger, each channel has an opaque object store: a member puts bytes in and gets an id; a member turns an id into a download address. How the id reaches the other side is up to your App — normally inside an event.

```js
// Send: reserve an address, upload straight to object storage, then tell the other side.
const bytes = new Uint8Array(await file.arrayBuffer());   // encrypt first if it must stay private
const { blob_id, put_url, headers } = await anna.peers.blob.create({ channel_uuid, size: bytes.length });
const put = await fetch(put_url, { method: "PUT", headers, body: bytes });
if (!put.ok) throw new Error(`upload failed: ${put.status}`);
await anna.peers.channel.append({ channel_uuid, client_msg_id: crypto.randomUUID(), body: btoa(JSON.stringify({ blob_id })) });

// Receive: the id comes out of an event you read.
const { get_url } = await anna.peers.blob.url({ channel_uuid, blob_id });
const res = await fetch(get_url);                         // 404 when the object does not exist
```

- `size` is the exact number of bytes you will upload, 1 byte to 20 MiB (`payload_too_large` above that). It is signed into the address together with `Content-Type: application/octet-stream`: send the returned `headers` unchanged and exactly `size` bytes, or object storage rejects the upload.
- The upload address is valid for 10 minutes, the download address for 5. Ask for a new one each time; do not store them.
- The bytes go **directly between the browser and object storage** and never through the platform's servers. The storage origin is already allowed in every bundle's `connect-src`.
- `peers.blob.create` follows the rules of `peers.channel.append` (`joined`, and `channel_unavailable` while either side has blocked the other). `peers.blob.url` follows `peers.channel.read`.
- `peers.blob.url` does not check that the object exists. An id that was never uploaded to, or whose channel is gone, yields an address that answers `404`.
- Attachments are **immutable and live as long as the channel**. There is no method to list, overwrite or delete one; when the channel is deleted its attachments are removed with it. Append the event only after the upload succeeded, so an id in the log always has bytes behind it.
- The platform stores the bytes as it stores event bodies: without interpreting them, and readable by it unless your App encrypted them. It never learns a file name or type from this API — every object is `application/octet-stream`.

> [!WARNING]
> Bytes from another user are untrusted. Never navigate to, open in a new window, or `<iframe>` a `blob:` URL made from them, and never let the sender choose its type: an SVG or HTML file opened as a document runs inside your App's origin. Show only image formats you chose to support (`image/png`, `image/jpeg`, `image/gif`, `image/webp`) in an `<img>`, and offer everything else as a download with type `application/octet-stream`.

## Consent and blocking

- A new channel is an **invitation**. Until the invited user accepts — with `peers.channel.respond`, or by opening a channel back — they cannot read or write it (`forbidden`), so nothing an inviter writes reaches them unasked.
- The inviter may write before the invitation is answered. Those events become readable once it is accepted.
- **Blocking is silent.** A blocked user who looks the blocker up, or opens a channel to them, gets `not_found`. In an existing channel, `peers.channel.append` answers `channel_unavailable` for both sides while either has blocked the other. The blocked user receives no event about it.
- Opening a channel to someone you have blocked answers `channel_unavailable`; unblock them first.

## Staying in sync

The platform tells every window of your App when one of the user's channels changed:

```js
const off = anna.peers.onEvent(({ channel_uuid, type, seq }) => {
  if (type === "event") {
    // A new event was appended; `seq` is its sequence number.
  } else {
    // "channel": membership, an invitation, a block or a published key changed.
  }
});
```

Hints are **best-effort and carry no content**. Treat one as a reason to call `peers.channel.read` or `peers.channel.list`, never as the data itself, and do not rely on receiving one:

- Re-read with `after_seq` when a hint arrives, when your window becomes visible again, and on a slow timer while a channel is open.
- The sender gets the hint too, so the user's other browsers and devices stay current.

## What the platform can see

`peers.*` is a relay with access control, not a privacy feature in itself. The platform stores every `body`, `public` value and attachment exactly as your App sends it, together with who wrote to whom, when, and how large each attachment is. If the content must stay private from the platform, encrypt it in your App before calling `peers.channel.append` or uploading an attachment, and publish only public key material with `peers.keys.publish`. Display names and avatars are account data, visible to the platform either way.

`peers.report` is the exception by design: `evidence` (up to 16 KB of text) is whatever the reporting user chooses to disclose, in the clear, alongside a `reason` of up to 500 characters.

## From an Executa

The same thirteen methods are available to your App's Executas as reverse RPCs — `peers/channel.open` for `peers.channel.open`, and so on — with the same arguments, results and rules, on the same data. A channel opened in the window is visible to the Executa and the other way round. See [Cross-User Messaging from an Executa](/developers/tools/executa-peers).

## Local development

`anna-app dev` forwards `peers.*` to the real platform when you are logged in, as you, for the App you are developing. Channels you open are real: the other user sees the invitation in their installed copy of the App. Attachments are real too, and need a platform that provides `peers.blob.*`. Hints are not delivered to the local harness — poll `peers.channel.read` while developing.

See [Local Development](/developers/apps/local-dev).

## Errors

| code | when |
|---|---|
| `peers_not_declared` | The manifest does not set `ui.host_api.peers: true` |
| `not_implemented` | `peers.*` is not enabled on this platform |
| `not_found` | Unknown user or `channel_uuid`; a channel that belongs to another App; a user who has blocked the caller |
| `forbidden` | Reading or writing a channel the caller has not joined — attachments included; answering an invitation that is not pending |
| `channel_unavailable` | Either side has blocked the other |
| `payload_too_large` | `body` over 64 KB, `public` over 4 KB, `evidence` over 16 KB, or an attachment `size` over 20 MiB |
| `invalid_arg` | Missing or malformed argument: invalid base64, a bad `client_msg_id`, `limit` out of range, a channel with yourself, a `size` that is not a positive integer, a `blob_id` that is not 32 hex characters |
| `not_implemented` (attachments) | Object storage is not configured on this platform |
