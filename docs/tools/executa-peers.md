---
title: "Cross-User Messaging"
description: "Let an Anna App's Executa exchange opaque events and attachments with the same App under another user's account, using the peers/* reverse RPCs."
section: tools
slug: executa-peers
order: 11
updated: 2026-12-02
estimated_minutes: 6
---

`peers/*` is the plugin-side twin of the App UI's [`peers.*` Host API](/developers/apps/app-ui-peers): an Executa that belongs to an Anna App can open channels with other users of that App, append and read events, publish a public key, and move attachments. The methods, arguments, results and rules are **the same on both sides, and so is the data** — a channel the user opened in the App's window is the channel the Executa sees.

Read [Cross-User Messaging](/developers/apps/app-ui-peers) for what a channel, an event, consent and blocking are. This page covers only what differs for a plugin.

Available from protocol **v2** onward.

## Pre-conditions

There is nothing to negotiate or declare in the Executa. Two things decide whether a call is allowed, and both belong to the **App**:

1. **The call carries an App identity.** The host authorizes `peers/*` with the invoke's `storage_token`, and uses the App named in it. An Executa bundled with an App carries that App's identity on every path; a `public` / `private` Executa carries one only while it is invoked from an App's window or async job — the exact conditions are those of [`scope: "app"` storage](/developers/tools/executa-storage#scopes). An Executa with no App behind the call is refused: the host never picks an App for it.
2. **That App declares the capability**: `ui.host_api.peers: true` in the [App manifest](/developers/apps/app-manifest#capability-declarations).

Everything is isolated per App, exactly as in the window: an Executa reaches only the channels of the App it is running for.

## Wire protocol

Reverse RPCs go out on the same stdin/stdout channel as [sampling](/developers/tools/executa-sampling) and [storage](/developers/tools/executa-storage). The method is `peers/` plus the Host API method name without its namespace:

```json
{
  "jsonrpc": "2.0",
  "id": "7c0e…",
  "method": "peers/channel.append",
  "params": {
    "channel_uuid": "6f1c1c1e-5b0a-4d53-9a7e-0d3c2f8e4b11",
    "client_msg_id": "0b6d2a54-7c3e-4f0a-9b1d-2e8f6a5c4d30",
    "body": "aGVsbG8="
  }
}
```

The Agent forwards it to the platform with the `storage_token` and returns the result unchanged: here `{"seq": 12, "created_at": "…"}`.

### Methods

| Method | Host API twin |
|---|---|
| `peers/me` | `peers.me` |
| `peers/lookup` | `peers.lookup` |
| `peers/keys.publish` | `peers.keys.publish` |
| `peers/channel.open` | `peers.channel.open` |
| `peers/channel.list` | `peers.channel.list` |
| `peers/channel.respond` | `peers.channel.respond` |
| `peers/channel.leave` | `peers.channel.leave` |
| `peers/channel.append` | `peers.channel.append` |
| `peers/channel.read` | `peers.channel.read` |
| `peers/block` | `peers.block` |
| `peers/report` | `peers.report` |
| `peers/blob.create` | `peers.blob.create` |
| `peers/blob.url` | `peers.blob.url` |

Arguments and results are in the [method table](/developers/apps/app-ui-peers#methods) of the App-side page.

## Receiving

Nothing is pushed to an Executa. Poll:

1. `peers/channel.list` — each channel reports its `last_seq`.
2. `peers/channel.read` with `after_seq` set to the last sequence number you hold — returns what is new, oldest first.

A [background task](/developers/tools/executa-lifecycle#background-execution) chooses its own interval. When the Agent is suspended the polling stops with it; on resume, read from the `seq` you stored and nothing is missed.

## Attachments

`peers/blob.create` and `peers/blob.url` return addresses on object storage; the plugin makes the HTTP request itself. `PUT` exactly `size` bytes with the returned `headers` within 10 minutes; `GET` within 5. See [Attachments](/developers/apps/app-ui-peers#attachments).

## SDK

The reference SDKs in [`anna-executa-examples/sdk`](https://github.com/whtcjdtc2007/anna-executa-examples/tree/main/sdk) ship a client for each language. Construct one per process and feed it every frame you read from stdin, as with the sampling and storage clients.

```python
import base64, uuid
from executa_sdk.peers import PeersClient, PeersError, PEERS_ERR_NOT_GRANTED

peers = PeersClient()

async def greet(username: str) -> int:
    try:
        channel = await peers.channel_open(username=username)
    except PeersError as err:
        if err.code == PEERS_ERR_NOT_GRANTED:
            raise RuntimeError("this Executa is not running for an App that declares peers") from err
        raise
    sent = await peers.channel_append(
        channel_uuid=channel["channel_uuid"],
        client_msg_id=uuid.uuid4().hex,          # reuse the same id when you retry
        body=base64.b64encode(b"hello").decode(),
    )
    return sent["seq"]
```

```js
const { PeersClient } = require("./sdk/nodejs/peers");   // methods mirror the wire names

const peers = new PeersClient();
const { channels } = await peers.channel.list();
for (const ch of channels) {
  const { events } = await peers.channel.read({ channel_uuid: ch.channel_uuid, after_seq: lastSeen(ch) });
  // …
}
```

```go
client := peers.New(peers.DefaultFrameWriter())
page, err := client.ChannelRead(channelUUID, peers.ReadOptions{AfterSeq: &last})
```

## Error codes

| Code | Name | When |
|---|---|---|
| `-32081` | `PEERS_NOT_GRANTED` | No `storage_token`; the call carries no App identity; the App does not declare `ui.host_api.peers`; `peers` is not enabled on this platform |
| `-32082` | `PEERS_INVALID_REQUEST` | Missing or malformed argument (`invalid_arg`) |
| `-32083` | `PEERS_NOT_FOUND` | Unknown user or channel; a channel of another App; a user who has blocked the caller |
| `-32084` | `PEERS_FORBIDDEN` | Reading or writing a channel the user has not joined |
| `-32085` | `PEERS_CHANNEL_UNAVAILABLE` | Either side has blocked the other |
| `-32086` | `PEERS_PAYLOAD_TOO_LARGE` | `body` over 64 KB, `public` over 4 KB, `evidence` over 16 KB, an attachment over 20 MiB |
| `-32089` | `PEERS_UPSTREAM` | The platform could not be reached or failed; a platform too old to know `peers/*` |
| `-32601` | Method not found | An Agent too old to know `peers/*` |

The SDK clients additionally raise `-32087` locally when no reply arrives within the call's timeout. `error.data.nexus_code` carries the platform's own error code (`not_found`, `channel_unavailable`, …) when there is one.

Every failure is an explicit error; a call never hangs because one side is older than the other.

## Two things to know

> [!WARNING]
> **An Executa that decrypts holds the keys.** If your App encrypts events end to end in the browser, giving an Executa the means to read them puts key material and plaintext on the machine the Agent runs on — for a Cloud Agent, a machine the platform operates. That is a different promise from "only the two browsers can read this"; make it knowingly and tell your users.

> [!WARNING]
> **Events are written by other people.** Treat the content of every event and attachment as untrusted input. Before handing it to an [Agent session](/developers/tools/executa-agent) or anything else that can call tools, remember that it may contain instructions aimed at the model, not at your user.

## Local development

- **`anna-app dev`** — an Executa bundled with the App you are developing has its `peers/*` calls forwarded to the real platform, as you, for that App, after the same declaration check as production. Channels and attachments are real.
- **`anna-app executa dev`** — pass `--app-slug <slug>` naming the App that owns the Executa. Without it `peers/*` answers `-32081`, as production does for an Executa with no App.

## See also

- [Cross-User Messaging (App UI)](/developers/apps/app-ui-peers) — the model, every method's arguments and results, consent, blocking, attachments.
- [Lifecycle](/developers/tools/executa-lifecycle) — per-invoke context and background execution.
- [Persistent Storage](/developers/tools/executa-storage#scopes) — when an Executa carries an App identity.
