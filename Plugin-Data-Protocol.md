# Plugin data protocol

Mumcord clients talk to each other through Mumble's standard **plugin data** channel (`PluginDataTransmission`, Mumble 1.4 and newer). This page documents every message Mumcord sends that way: its id, its structure, who sends it to whom and what a bot or another client can do with it.

Audience: developers of bots and integrations. Everything here works on an unmodified, standard Mumble server; Mumcord uses no private protocol extensions and nothing on the server side.

The source of truth is the code. Each section names the file that defines the format.

## Contents

- [Basics](#basics)
- [Overview of the ids](#overview-of-the-ids)
- [`mumcord.hello`: recognising Mumcord clients](#mumcordhello-recognising-mumcord-clients)
- [`mumcord.nowplaying`: shared music track](#mumcordnowplaying-shared-music-track)
- [`mumcord.nowgaming`: shared game](#mumcordnowgaming-shared-game)
- [`mumcord.image`: full-size images](#mumcordimage-full-size-images)
- [`mumcord.history`: chat history sync](#mumcordhistory-chat-history-sync)
- [`mumcord.p2p`: direct connection signalling](#mumcordp2p-direct-connection-signalling)
- [`mumcord.watch`: watch party](#mumcordwatch-watch-party)
- [`mumcord.screen`: screen share signalling](#mumcordscreen-screen-share-signalling)
- [Direct connection streams](#direct-connection-streams)
- [Flow diagrams](#flow-diagrams)
- [Size limits](#size-limits)
- [What is not plugin data](#what-is-not-plugin-data)
- [What a bot can do](#what-a-bot-can-do)
- [What official Mumble clients see](#what-official-mumble-clients-see)

## Basics

### The transport

A plugin data message is the Mumble control message `PluginDataTransmission` (message type 26 in `Mumble.proto`):

| Field | Number | Meaning |
|---|---|---|
| `senderSession` | 1 | Set by the server to the real sender. Clients never trust a sender named inside a payload. |
| `receiverSessions` | 2 | The sessions the server forwards the message to. There is no "whole channel" or "whole server" target; the sender lists every receiver. |
| `data` | 3 | The payload bytes (JSON or binary, see each id). |
| `dataID` | 4 | A string naming the payload type, here always `mumcord.<name>`. |

The server does not look into `data`. It only forwards it.

### Server limits

A standard Mumble server (murmur / mumble-server) enforces these limits and **silently drops** anything above them:

- **Size:** at most **1000 bytes** of `data` per message (and a short `dataID`). Mumcord's encoders always stay at or below 1000 bytes; longer content is chunked or shortened.
- **Rate:** per user, about **4 plugin messages per second with a burst of 15** (server defaults `pluginmessagelimit` and `pluginmessageburst`). Mumcord paces its own bulk traffic (image chunks, history sync) below that, at about 3 per second with a burst of 10, so that small messages like playback commands still get through.

A bot that sends faster than the limit loses messages without any error. Pace your sends.

### Common rules

- **Versioning.** Every JSON payload has a version field `v`. Binary payloads are versioned by their message kinds. The table in the next section says which versions each id accepts.
- **Unknown fields are ignored.** Receivers read the fields they know and skip the rest, so newer versions can add optional fields. A message of an unknown type (`t`) or an unknown binary kind is dropped as a whole.
- **Feature gating.** Most Mumcord-only messages are sent only to people who announced the matching feature in their hello (see [`mumcord.hello`](#mumcordhello-recognising-mumcord-clients)). Official clients never announce anything, so they never receive these messages.
- **Untrusted input.** Everything received comes from another client and is untrusted. Mumcord checks the size before parsing, caps every list and string, validates ids, links and addresses, sanitizes text before it is shown, and ignores messages from people who are not where they would have to be (for example not in the same channel). Bots and other clients must do the same.
- **Own messages.** The server does not echo a message back to its sender. A client that wants to show its own state does so locally.

## Overview of the ids

| `dataID` | Encoding | Version sent | Versions accepted | Sent to | Feature gate | Defined in |
|---|---|---|---|---|---|---|
| `mumcord.hello` | JSON | 1 | 1 and higher | everyone on the server, later joiners | none | `crates/engine/src/mumcord.rs` |
| `mumcord.nowplaying` | JSON | 1 | 1 and higher | everyone on the server | none | `crates/engine/src/now_playing/payload.rs` |
| `mumcord.nowgaming` | JSON | 1 | 1 and higher | everyone on the server | none | `crates/engine/src/now_gaming/payload.rs` |
| `mumcord.image` | binary | – | kinds 1 to 5 | one person (the image's sender) | `full-image` | `crates/engine/src/full_image/wire.rs` |
| `mumcord.history` | JSON header + binary body | 1 | 1 and higher | everyone on the server, then single holders | none | `crates/engine/src/history_sync/wire.rs` |
| `mumcord.p2p` | JSON | 1 | 1 and higher | one person | `p2p` | `crates/p2p/src/signal.rs` |
| `mumcord.watch` | JSON | 2 | 1 and higher | Mumcord users in the own channel | `watch-party` | `crates/engine/src/watch_party.rs` |
| `mumcord.screen` | JSON | 1 | 1 and higher | Mumcord users in the own channel | `screen-share` | `crates/engine/src/screen_share/signal.rs` |

Every id accepts version 1 and higher; only `v` below 1 or a message missing required fields is dropped. Unknown fields are ignored. The rule for changes: a minor addition (a new optional field) keeps `v` at 1, so older clients keep working; a breaking change with different meaning gets a new `dataID` (or a new feature name), and clients send both during the transition.

## `mumcord.hello`: recognising Mumcord clients

**Purpose.** Lets Mumcord clients recognise each other (the Mumcord badge) and learn which Mumcord features the other side supports. Every other Mumcord-only message depends on it.

**When and to whom.**

- Right after the connection finished syncing, the client sends one hello to **everyone** on the server.
- Everyone who joins later gets one hello, once per stay.
- A client that receives a hello from someone it has not greeted yet answers once, directly. Two clients that connect at the same moment therefore still learn about each other, without ping-pong.
- Hellos from unknown sessions or from the own session are ignored.

**Encoding.** JSON object.

| Field | Type | Meaning |
|---|---|---|
| `app` | string | Always `"mumcord"`. Anything else is not a Mumcord hello. |
| `v` | integer | Version, currently `1`. `0` is invalid; higher versions are accepted. |
| `features` | array of strings | What the sender can do. Optional (default empty). |

Feature names are 1 to 32 characters of `a-z`, `0-9`, `-` and `.`. At most 16 are kept; invalid names are skipped, duplicates removed.

**Example.**

```json
{"app":"mumcord","v":1,"features":["now-playing","now-gaming","full-image","p2p","watch-party","screen-share"]}
```

**Known features.**

| Feature | Means the client handles |
|---|---|
| `now-playing` | `mumcord.nowplaying` |
| `now-gaming` | `mumcord.nowgaming` |
| `full-image` | `mumcord.image` requests (and full images over a direct connection) |
| `p2p` | `mumcord.p2p` signalling and direct connections |
| `watch-party` | `mumcord.watch` |
| `screen-share` | `mumcord.screen` |

History sync has no feature name: its requests go to everyone, and only Mumcord clients answer.

**Privacy.** No personal data. It only reveals that the sender runs Mumcord and which features it has.

## `mumcord.nowplaying`: shared music track

**Purpose.** Shares the track the user is playing in their media player ("Now playing"). Only sent while the user has the setting on.

**When and to whom.** To **everyone** on the server (except the sender): on every change (new track, play or pause, seek), again every 30 seconds, and once to each person who joins. Official clients ignore it; they see a short "🎵 Artist – Title" line in the user's comment instead.

**Encoding.** JSON object, version `1`. All fields except `v` are optional.

| Field | Type | Meaning |
|---|---|---|
| `v` | integer | Sent as `1`; `1` and higher are accepted, `0` is dropped. |
| `title` | string | Track title, at most 120 characters. Missing title means "nothing playing". |
| `artist` | string | At most 120 characters. |
| `album` | string | At most 120 characters. |
| `art` | string | Cover image link, `http` or `https` only, at most 300 bytes. Other links are dropped. |
| `pos_ms` | integer | Playback position in milliseconds at the time of `ts`. |
| `dur_ms` | integer | Track length in milliseconds; `0` or missing means unknown. |
| `playing` | boolean | `true` while playing, `false` while paused. |
| `ts` | integer | Sender's clock, Unix milliseconds. |

The sender keeps the payload under 1000 bytes by dropping the cover link, then the album, then shortening title and artist. Receivers anchor the position to their own time of arrival rather than `ts`, so clock differences between computers do not matter.

**Examples.**

```json
{"v":1,"title":"Example Song","artist":"Example Artist","album":"Example Album","art":"https://covers.example.com/123.jpg","pos_ms":42000,"dur_ms":215000,"playing":true,"ts":1767225600000}
```

Stopped sharing or nothing playing:

```json
{"v":1}
```

**Privacy.** Shows what the user listens to. A cover link may point to any web server; Mumcord only loads covers through its guarded link-preview fetcher and only while link previews are on. Receivers must not load the link blindly.

## `mumcord.nowgaming`: shared game

**Purpose.** Shares the game the user is playing ("Now gaming"), with an optional join link. Only sent while the user has the setting on.

**When and to whom.** Like now playing: to **everyone** on the server, on every change, again every 60 seconds, and once to each person who joins. Official clients see a "🎮 Game" line in the comment instead.

**Encoding.** JSON object, version `1`.

| Field | Type | Meaning |
|---|---|---|
| `v` | integer | Sent as `1`; `1` and higher are accepted, `0` is dropped. |
| `game` | string | Game name, at most 100 characters. Missing means "not playing". |
| `steam_app_id` | integer | Steam app id, if known. Used to fetch the game icon from the Steam CDN. |
| `started_at` | integer | Sender's clock, Unix milliseconds, when the game was first detected. |
| `join` | string | Join link. Only `steam://connect/<host>:<port>` is accepted: a plain host name or IPv4 address and a port from 1 to 65535. Anything else is dropped, because the link is handed to the operating system on "Join game". |

**Examples.**

```json
{"v":1,"game":"Example Game","steam_app_id":123456,"started_at":1767225600000,"join":"steam://connect/192.0.2.10:27015"}
```

Not playing:

```json
{"v":1}
```

**Privacy.** Shows what the user plays and, with `join`, the address of the game server. Receivers must validate the join link exactly as described before acting on it.

## `mumcord.image`: full-size images

**Purpose.** A chat message can only carry an image that fits the server's message limit, so Mumcord sends a thumbnail in the chat message and keeps the original locally. Other Mumcord users can then fetch the full image from the original sender. A direct connection is tried first (see [Direct connection streams](#direct-connection-streams)); plugin data is the fallback.

**The reference in the chat message.** The thumbnail `<img>` carries the attribute `data-mumcord-full="<sha256 as 64 lowercase hex digits>:<size in bytes>"`. Official clients ignore the attribute and show the thumbnail.

```html
<img src="data:image/jpeg;base64,..." data-mumcord-full="9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08:204800">
```

**When and to whom.** The requester sends to **the original sender only**, and only when that person announced `full-image`. The sender answers the requester only.

**Encoding.** Binary. Every message starts with a one-byte kind and a 4-byte transfer id that the requester picks. Integers are big-endian.

| Kind | Message | Rest of the message |
|---|---|---|
| 1 | `Get` | SHA-256 of the wanted image (32 bytes) |
| 2 | `Queued` | – (the request waits behind other transfers) |
| 3 | `Start` | image size in bytes (u32) |
| 4 | `Chunk` | chunk index (u32), then 1 to 960 image bytes |
| 5 | `Unavailable` | – (the image is not, or no longer, available, or the sender is busy) |

**Example** (hex, transfer id `0x0000002a`):

```text
Get:    01 0000002a 9f86d081...b0f00a08        (1 + 4 + 32 bytes)
Start:  03 0000002a 00032000                   (size 204800)
Chunk:  04 0000002a 00000000 <960 bytes>       (first chunk)
```

**Flow and limits.**

- The sender serves only images it sent itself, only while "Offer my full-size images" is on, one transfer at a time in arrival order. At most 4 requests wait in its queue (more get `Unavailable`), and each requester gets at most 6 requests per minute (more are ignored).
- Chunks are paced below the server's rate limit. Chunks must arrive in order.
- The receiver runs at most 3 downloads at once, with timeouts for a missing answer, a long queue and a stalled transfer.
- Full images are at most 512 KiB and 3840 pixels per side. The receiver accepts the bytes only if size and SHA-256 match the reference, the content is a real PNG, JPEG, GIF or WebP (by its bytes, not a claimed type) and it decodes completely.

**Privacy.** Carries an image the user already posted in a channel or private chat. The request reveals that someone opened it.

## `mumcord.history`: chat history sync

**Purpose.** Mumble servers keep no chat history. When a Mumcord user joins or follows a channel, or asks for earlier messages, their client asks other Mumcord clients for the channel messages from before it started receiving the channel live, and fetches only what it is missing.

**Encoding.** A compact JSON header, optionally followed by a newline (`\n`) and a binary body:

```text
{"v":1,"t":"part","r":7,"i":0,"last":false}\n<body bytes>
```

Header fields: `v` (sent as `1`; `1` and higher are accepted), `t` (packet type), `r` (request id chosen by the requester, u32), plus the fields below. Times are Unix milliseconds. `c` is the Mumble channel id.

| `t` | Direction | Fields | Body | Meaning |
|---|---|---|---|---|
| `areq` | requester → everyone | `c`, `from`, `to` | – | Who holds messages of channel `c` in `[from, to)`? |
| `avail` | holder → requester | `c`, `n`, `old`, `new` | – | The holder has `n` messages, from `old` to `new`. |
| `hreq` | requester → holder | `c`, `from`, `to` | – | Send me the hashes of your messages in `[from, to)`. |
| `hashes` | holder → requester | `i`, `last` | 8-byte hashes | Chunk `i` of the hash list, oldest first. |
| `get` | requester → holder | – | bitmap | Send the messages whose bits are set (bit `k` of byte `k / 8`, least significant bit first, is hash `k`). |
| `part` | holder → requester | `i`, `last` | slice of a JSON array | Chunk `i` of the message stream; join all chunks to get the array. |
| `deny` | holder → requester | – | – | The holder does not answer request `r`. |

Each message in the joined `part` stream:

| Field | Type | Meaning |
|---|---|---|
| `ts` | integer | Time the holder received it, Unix milliseconds. |
| `n` | string | Sender name (kept up to 128 characters). |
| `h` | string | Sender's certificate hash, if they had one. Optional. |
| `b` | string | Message body as sanitized HTML. The receiver sanitizes it again. |

**Examples.**

```text
{"v":1,"t":"areq","r":7,"c":3,"from":1766620800000,"to":1767225600000}
{"v":1,"t":"avail","r":7,"c":3,"n":120,"old":1766700000000,"new":1767200000000}
{"v":1,"t":"part","r":7,"i":0,"last":true}\n[{"ts":1767200000000,"n":"Alice","h":"0123456789abcdef0123456789abcdef01234567","b":"Hello &lt;3"}]
```

**Hashes.** A hash is the first 8 bytes of SHA-1 over these parts, each followed by a zero byte: `mumcord-history-v1`, the channel path (channel names joined with `/`), the sender (`cert:<hash>` or `name:<name>`), the send time in whole seconds as a decimal string, and the normalized body (tags removed, common HTML entities decoded, whitespace collapsed). Because every client stamps messages with its own clock, comparisons also try the second before and after. See `crates/engine/src/history_sync/hash.rs`.

**Flow and limits.**

- The requester collects `avail` answers for 1.5 seconds, asks the 3 largest holders for hash lists, spreads the missing hashes across them and fetches them. If a holder drops out, the rest is fetched from another one.
- A sync reaches back at most 7 days and covers at most 500 messages per request. Messages with bodies over 8 KiB (for example inline images) are not synced; one answer is at most 256 KiB.
- Holders answer only while the user has "share history" on, only for **channel** messages (never private chats), and only up to the moment the requester started receiving that channel live (as the holder saw it). Later ranges are clamped.
- Abuse limits: a per-person request budget, at most 3 answers prepared at once, size caps on everything; data that does not answer an own open request is ignored. Outgoing packets are paced at about 3 per second and sent round robin per receiver.

**Privacy.** Carries chat messages, sender names and certificate hashes of a channel. Only answered for people the holder saw arrive in that channel, and only for messages from before they arrived. Received bodies are untrusted HTML and must be sanitized before rendering.

## `mumcord.p2p`: direct connection signalling

**Purpose.** Introduces two Mumcord clients so they can open a direct, encrypted connection for large data (full images, screen share media). There is no STUN, TURN or relay server by design: candidates are the machine's IPv6 and LAN addresses and a router port mapping (PCP, NAT-PMP or UPnP). If no path works, features fall back to plugin data or are not available.

**When and to whom.** To **one person** who announced `p2p`, and only after the user allowed direct connections (an offer or answer reveals the machine's addresses and may open a router port). An offer that arrives before the user decided is declined.

**Encoding.** JSON object, version `1`.

| Field | Type | Meaning |
|---|---|---|
| `v` | integer | Sent as `1`; `1` and higher are accepted, `0` is dropped. |
| `t` | string | `offer`, `answer` or `decline`. |
| `s` | string | Connection attempt id, exactly 16 lowercase hex digits. The answer repeats the offer's id. |
| `c` | array of strings | Address candidates `ip:port` (IPv6 in brackets), at most 8. Port 0, unspecified, multicast, broadcast, IPv6 link-local and IPv4-mapped IPv6 addresses are rejected. Omitted when empty. |
| `r` | string | Only for `decline`: `declined` (user did not allow it) or `unavailable` (allowed, but could not be set up). |

**Examples.**

```json
{"v":1,"t":"offer","s":"00ff00ff00ff00ff","c":["203.0.113.5:40000","[2001:db8::1]:40000"]}
{"v":1,"t":"answer","s":"00ff00ff00ff00ff","c":["198.51.100.7:41000"]}
{"v":1,"t":"decline","s":"00ff00ff00ff00ff","r":"declined"}
```

**The connection.** QUIC with mutual TLS and the ALPN `mumcord-p2p/1`. Each side presents its Mumble client certificate and accepts the other only if the certificate's hash equals the hash the Mumble server reports for that user (`UserState.hash`). There is one connection per pair of users on a server, shared by all features (see [Direct connection streams](#direct-connection-streams)).

**Privacy.** The candidates are IP addresses of the user's machine, including LAN addresses. That is why nothing is sent without the user's consent. Receivers must never dial addresses they did not ask for.

## `mumcord.watch`: watch party

**Purpose.** A YouTube watch party in the user's channel. Every participant plays the video in their own embedded player; only playback commands and the shared playlist travel.

**When and to whom.** To the **Mumcord users in the sender's own channel** who announced `watch-party`. Receivers ignore messages from anyone who is not in their own channel.

- Starting a party invites everyone in the channel; their clients join only when the user clicks "Join".
- Everyone who joined may play, pause, seek and edit the playlist. Commands and playlist edits from people who have not joined are ignored.
- Someone who enters the channel later gets the current state from exactly one participant: the host while they are in the party, otherwise the participant with the lowest session number. Every client computes the same answerer.
- Leaving the channel or the server leaves the party; it ends when nobody is left.
- If two parties are started at the same time, the one whose starter has the lower session wins everywhere.

**Encoding.** JSON object with `v` (sent: `2`, accepted: `1` and higher) and a type `t`. Positions are milliseconds into the video. Video ids must be exactly 11 characters of `A-Z`, `a-z`, `0-9`, `-` and `_` (a YouTube video id); anything else is dropped.

| `t` | Fields | Meaning |
|---|---|---|
| `start` | `video` | The sender started a party for this video, paused at the start. |
| `join` | – | The sender joined the party. |
| `leave` | – | The sender left the party. |
| `cmd` | `cmd`: `{"kind":"play"\|"pause"\|"seek","position_ms":<u32>}` | A playback command. |
| `state` | `video`, `playing`, `pos`, `starter`, `members`, `last`, `cur`, `skip` | The full party, for someone who came into the channel later. |
| `pl` | `ops`: array of playlist edits | Playlist edits, bundled (version 2). |
| `next` | `from`, `id`, `video`, `skip` | The sender went on from entry `from` to entry `id` playing `video`; `skip` is `true` when skipped instead of ended (version 2). |

`state` fields: `video` (id), `playing` (boolean), `pos` (u32 ms), `starter` (session), `members` (sessions that joined, at most 32 are tracked and the list is checked against the people in the channel), `last` (optional `{"by":<session>,"cmd":{...}}`, who did what last), `cur` (entry id of the current video, `0` for the video the party started with; version 2), `skip` (optional session of who skipped to it; version 2).

Playlist edits (`o` is the operation, `c` a Lamport clock, `k` a sort key; entries are ordered by `k`, ties broken by `id`):

| `o` | Fields | Meaning |
|---|---|---|
| `add` | `id`, `v` (video id), `k`, `c`, optional `by` | Adds an entry. `by` names who added it when that is not the sender. |
| `rm` | `id` | Removes an entry for good; a later add or move of that id is ignored. |
| `mv` | `id`, `k`, `c` | Moves an entry; of two moves the higher `c` wins. |

The playlist holds at most 50 entries. Edits are bundled and sent at most once per second.

**Examples.**

```json
{"v":2,"t":"start","video":"abcDEF12345"}
{"v":2,"t":"cmd","cmd":{"kind":"pause","position_ms":61500}}
{"v":2,"t":"state","video":"abcDEF12345","playing":true,"pos":61500,"starter":12,"members":[12,15],"last":{"by":15,"cmd":{"kind":"play","position_ms":61500}},"cur":0}
{"v":2,"t":"pl","ops":[{"o":"add","id":3141592,"v":"ghiJKL67890","k":1.0,"c":4}]}
{"v":2,"t":"next","from":0,"id":3141592,"video":"ghiJKL67890","skip":false}
```

**Compatibility.** Version 1 clients drop `pl` and `next` (unknown `t`) and ignore the new `state` fields.

**Privacy.** Shows which video the channel watches and who joined. Only video ids travel; Mumcord never puts anything but a validated id into a player URL.

## `mumcord.screen`: screen share signalling

**Purpose.** Agrees who shares a screen and who watches it. The media itself never travels as plugin data; it goes over a direct connection (see [Direct connection streams](#direct-connection-streams)).

**When and to whom.** To the **Mumcord users in the own channel** who announced `screen-share`.

- A sharer sends `share` to everyone there when it starts, again on every change, to each Mumcord user who comes in later, and with `live: false` when it stops.
- A viewer sends `watch` to the sharer. The sharer answers `accept` (the viewer then opens a screen stream to the sharer over the direct connection) or `full` once 8 people watch.
- `unwatch` ends watching; `viewers` tells the viewers who else watches.
- Leaving the channel ends the own share and everything watched.

**Encoding.** JSON object with `v` (sent: `1`, accepted: `1` and higher) and a type `t`.

| `t` | Fields | Meaning |
|---|---|---|
| `share` | `live`, `paused`, `sound` (booleans) | The sender's share: live or not, paused, with sound. |
| `watch` | – | The sender wants to watch the receiver's share. |
| `accept` | – | The receiver may watch the sender's share now. |
| `full` | – | The sender's share already has 8 viewers. |
| `unwatch` | – | The sender stopped watching the receiver's share. |
| `viewers` | `list` (sessions, at most 8) | Everyone watching the sender's share. Must be checked against the people in the channel. |

**Examples.**

```json
{"v":1,"t":"share","live":true,"paused":false,"sound":true}
{"v":1,"t":"watch"}
{"v":1,"t":"viewers","list":[15,23]}
```

**Privacy.** Reveals that someone shares their screen and who watches. The picture and sound are only sent to accepted viewers over the encrypted direct connection.

## Direct connection streams

Not plugin data, but the other half of `mumcord.p2p`. After the QUIC connection is set up, a feature opens a stream; its first byte is the stream kind:

| Kind | Feature | Format |
|---|---|---|
| `1` | Full image | Request: the image's SHA-256 (32 bytes). Reply: `0` and the size (u32, big-endian) followed by the image, or `1` (unavailable). Same rules as `mumcord.image`. |
| `2` | Screen share | The sharer writes frames back to back. The viewer's direction carries single-byte requests; `1` asks for a keyframe, unknown bytes are ignored. |

Screen share frame header (20 bytes, big-endian), followed by the payload:

| Bytes | Field |
|---|---|
| 1 | Version, `1`. Another version ends the stream. |
| 1 | Kind: `1` video (VP9), `2` audio (Opus) |
| 1 | Flags: bit 0 keyframe, all other bits zero |
| 1 | Temporal layer, at most 3 |
| 8 | Capture timestamp in microseconds |
| 2 | Width in pixels (0 for audio) |
| 2 | Height in pixels (0 for audio) |
| 4 | Payload size in bytes (not 0; video at most 4 MiB, audio at most 4 KiB) |

Video is at most 7680 × 4320. See `crates/engine/src/screen_share/wire.rs`.

## Flow diagrams

In every diagram, messages marked `plugin data` are relayed by the Mumble server (which does not read them). Messages marked `direct` go straight between the two clients over QUIC and never touch the server.

### 1. Hello and capability discovery

```mermaid
sequenceDiagram
    participant A as Client A (joins)
    participant S as Mumble server
    participant B as Client B (already there)
    A->>S: connect, sync finished
    S-->>B: UserState (A joined)
    A->>S: plugin data mumcord.hello (to everyone)
    S-->>B: relayed hello
    B->>S: plugin data mumcord.hello (one answer, direct to A)
    S-->>A: relayed hello
    Note over A,B: Both now know the other runs Mumcord and which features it has
```

### 2. Now playing / now gaming

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as Mumble server
    participant B as Client B (any Mumcord client)
    A->>A: track or game changes
    A->>S: plugin data mumcord.nowplaying / mumcord.nowgaming
    S-->>B: relayed to everyone who announced the feature
    loop every 30 s (music) / 60 s (game)
        A->>S: same payload again
        S-->>B: relayed
    end
    Note over B,S: A newcomer gets the current payload once, right after their hello
```

### 3. History sync

```mermaid
sequenceDiagram
    participant R as Requester
    participant S as Mumble server
    participant H as Holders (up to 3 used)
    R->>S: areq (channel, from, to) to everyone
    S-->>H: relayed
    H->>S: avail (count, oldest, newest)
    S-->>R: relayed, collected for 1.5 s
    R->>S: hreq to the largest holders
    S-->>H: relayed
    H->>S: hashes chunks (8-byte hashes, last=true on final)
    S-->>R: relayed
    R->>S: get (bitmap of missing hashes)
    S-->>H: relayed
    H->>S: part chunks (JSON array slices)
    S-->>R: relayed, joined into one message stream
    Note over R,H: deny if the holder refuses. At most 500 messages, 7 days, 256 KiB per answer
```

### 4. Direct connection setup

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as Mumble server
    participant B as Client B
    A->>S: plugin data mumcord.p2p offer (session id, address candidates)
    S-->>B: relayed
    Note over B: User must allow direct connections, otherwise decline
    B->>S: plugin data mumcord.p2p answer (candidates)
    S-->>A: relayed
    A-->>B: QUIC connect (direct), mutual TLS
    Note over A,B: Each side accepts the other only if the certificate hash equals UserState.hash from the server
    alt direct path works
        A-->>B: feature streams (direct, server not involved)
    else decline, no answer within 15 s or no path
        Note over A,B: Feature falls back to plugin data, or is not available
    end
```

### 5. Full-size image transfer

```mermaid
sequenceDiagram
    participant R as Requester
    participant S as Mumble server
    participant O as Original sender
    R->>R: open thumbnail with data-mumcord-full
    opt direct connection allowed and possible
        R-->>O: stream kind 1 with SHA-256 (direct)
        O-->>R: 0 + size + image bytes (direct)
    end
    Note over R,O: If there is no direct path (or it fails), fall back to plugin data
    R->>S: plugin data mumcord.image Get (SHA-256)
    S-->>O: relayed
    O->>S: Queued (optional, if busy)
    O->>S: Start (size)
    S-->>R: relayed
    loop 960 bytes per chunk, paced
        O->>S: Chunk (index, bytes)
        S-->>R: relayed
    end
    R->>R: check size, SHA-256, real image format, full decode
    Note over O,R: Unavailable if the image is gone or the sender is busy
```

### 6. Watch party

```mermaid
sequenceDiagram
    participant A as Client A (starter)
    participant S as Mumble server
    participant B as Client B (same channel)
    participant C as Client C (enters later)
    A->>S: start (video), paused
    S-->>B: relayed, B sees an invitation
    B->>S: join (after clicking Join)
    S-->>A: relayed
    A->>S: cmd play / pause / seek
    S-->>B: relayed, B plays the same position
    B->>S: pl add (playlist entry)
    S-->>A: relayed (edits bundled, at most 1 per second)
    A->>S: next (from, id, video)
    S-->>B: relayed
    C->>S: enters the channel
    Note over A,C: Exactly one participant answers (host, else lowest session)
    A->>S: state (video, playing, position, members, playlist cursor)
    S-->>C: relayed, C can click Join
```

### 7. Screen share

```mermaid
sequenceDiagram
    participant A as Sharer
    participant S as Mumble server
    participant V as Viewer
    A->>S: mumcord.screen share (live)
    S-->>V: relayed to Mumcord users in the channel
    V->>S: watch
    S-->>A: relayed
    alt fewer than 8 viewers
        A->>S: accept
        S-->>V: relayed
        V-->>A: open QUIC stream kind 2 (direct)
        loop while sharing
            A-->>V: frames, video VP9 and Opus audio (direct)
        end
        V-->>A: keyframe request, byte 1 (direct)
        A->>S: viewers (list of sessions)
        S-->>V: relayed
    else already 8 viewers
        A->>S: full
        S-->>V: relayed
    end
    V->>S: unwatch
    S-->>A: relayed
    A->>S: share (live: false) when stopping
    S-->>V: relayed
```

## Size limits

Every plugin data message is at most **1000 bytes** of `data` (`PLUGIN_DATA_MAX`, `crates/protocol/src/client.rs`). Bulk features cut their content into packets of about 900 body bytes (`BODY_BUDGET` = 1000 - 100 for the header) or less. The server drops anything larger.

| Area | Limit | Value | Source |
|---|---|---|---|
| Any plugin data | Bytes per message | 1000 | `protocol/src/client.rs` |
| Sending pace | Bulk packets | about 3 per second, burst 10 | see Server limits above |
| Now playing | Title, artist, album | 120 characters each | `now_playing/payload.rs` |
| Now playing | Cover link | 300 bytes | `now_playing/payload.rs` |
| Now gaming | Game name | 100 characters | `now_gaming/payload.rs` |
| Hello | Features | 16 names, 32 characters each | `mumcord.rs` |
| History sync | Messages per request | 500 (`MAX_MESSAGES`) | `history_sync/wire.rs` |
| History sync | Body per stored message | 8 KiB (`MAX_BODY`); larger ones such as inline images are not synced | `history_sync/core.rs` |
| History sync | Message stream per answer | 256 KiB (`MAX_STREAM`) | `history_sync/core.rs` |
| History sync | Hash length | 8 bytes (`HASH_LEN`) | `history_sync/wire.rs` |
| History sync | Hashes per chunk | 112 (900 / 8) | `history_sync/wire.rs` |
| History sync | Holders asked | 3 (`MAX_HOLDERS`) | `history_sync/core.rs` |
| History sync | Answers prepared at once | 3 (`MAX_SERVES`) | `history_sync/core.rs` |
| History sync | Age | 7 days | `history_sync/core.rs` |
| Full image | Image bytes per chunk | 960 | `full_image/wire.rs` |
| Full image | Image size | 512 KiB, 3840 pixels per side | `full_image/check.rs` |
| Full image | Requests waiting at the sender | 4 | `full_image/transfer.rs` |
| Full image | Requests per person per minute | 6 | `full_image/transfer.rs` |
| Full image | Downloads at once | 3 | `full_image/transfer.rs` |
| Direct connection | Candidates per offer | 8 | `p2p/src/signal.rs` |
| Watch party | Playlist entries | 50 | `watch_party/playlist.rs` |
| Watch party | Tracked participants | 32 | `watch_party.rs` |
| Watch party | Playlist edit bundle | split to fit 1000 bytes, sent at most once per second | `watch_party/playlist.rs` |
| Screen share | Viewers per sharer | 8 (the ninth gets `full`) | `screen_share/signal.rs` |
| Screen share | Video frame payload | 4 MiB | `screen_share/wire.rs` |
| Screen share | Audio packet payload | 4 KiB | `screen_share/wire.rs` |
| Screen share | Picture size | 7680 x 4320 | `screen_share/wire.rs` |

## What is not plugin data

- **Positional audio** uses Mumble's standard plugin context and identity fields (`UserState`), the same as the official Mumble client.
- **Profiles, avatars, friends, following channels** use standard Mumble features (comments, textures, certificates, channel listening) or are local only. There is no plugin data for them, so there is no "request a profile" message.

## What a bot can do

A bot is just another Mumble client, so it can take part in any of these protocols with a Mumble library that can send and receive `PluginDataTransmission`. Mumcord cannot tell a bot from a Mumcord client; it treats both as untrusted.

Ideas:

- **Be recognised.** Send a `mumcord.hello` to everyone after connecting and to people who join. Announce only features you really implement.
- **Announce now playing.** A music bot can send `mumcord.nowplaying` to everyone on the server whenever its track changes and every 30 seconds, so Mumcord users see the track, progress bar and cover on the bot.
- **Announce a game server.** Send `mumcord.nowgaming` with a `steam://connect/` link, so Mumcord users get a "Join game" button.
- **Follow or control a watch party.** Announce `watch-party`, sit in the channel, read `start`, `state`, `cmd` and `pl` messages to log what is being watched, or `join` and send `pl` edits to add videos to the playlist (for example from a chat command).
- **Read share announcements.** Announce `screen-share` and read `share` messages to post "Alice started sharing" in a log. Watching the stream itself needs a full QUIC client with Mumble certificate checks and a VP9 decoder.
- **Serve history.** A bot that logs a channel could answer `mumcord.history` requests, so Mumcord users get earlier messages even when no other Mumcord user is online. It must follow the same privacy rules (channel messages only, only before the requester arrived) and the hash format exactly.

Rules for bots:

- Stay below the server rate limit (about 4 messages per second, burst 15) and the 1000-byte size limit.
- Send Mumcord-only messages only to people who announced the matching feature.
- Validate everything you receive: sizes, versions, ids, links, addresses and session lists.
- Keep the user's privacy: do not log or forward chat contents, addresses or listening and gaming data beyond what your users expect.

### Example: sending plugin data

Pseudo-code for a library that exposes the generated `Mumble.proto` messages:

```python
import json

def send_plugin_data(conn, receivers, data_id, payload_bytes):
    if len(payload_bytes) > 1000:
        raise ValueError("standard servers drop plugin data over 1000 bytes")
    msg = MumbleProto.PluginDataTransmission()
    msg.receiverSessions.extend(receivers)  # every receiver must be listed
    msg.dataID = data_id
    msg.data = payload_bytes
    conn.send_message(26, msg)  # 26 = PluginDataTransmission

def others(conn):
    return [s for s in conn.users if s != conn.own_session]

# After the connection synced: say hello and announce the bot's track.
hello = {"app": "mumcord", "v": 1, "features": ["now-playing"]}
send_plugin_data(conn, others(conn), "mumcord.hello", json.dumps(hello).encode())

track = {"v": 1, "title": "Example Song", "artist": "Example Artist",
         "pos_ms": 0, "dur_ms": 215000, "playing": True, "ts": now_unix_ms()}
send_plugin_data(conn, others(conn), "mumcord.nowplaying", json.dumps(track).encode())

# Receiving: the server sets the real sender.
def on_plugin_data(msg):
    if msg.dataID != "mumcord.watch" or len(msg.data) > 1000:
        return
    if msg.senderSession not in users_in_my_channel():
        return
    try:
        packet = json.loads(msg.data)
    except ValueError:
        return
    if packet.get("v", 0) >= 1 and packet.get("t") == "start":
        log_video(packet.get("video"))  # validate: 11 chars of A-Z a-z 0-9 - _
```

## What official Mumble clients see

Nothing. Official Mumble clients ignore plugin data with ids they do not know, and Mumcord sends feature-gated messages only to people who announced the feature, which official clients never do. Hellos, now playing, now gaming and history requests do reach official clients, and they drop them silently. Where it helps, Mumcord adds a fallback that official clients can see: the "🎵" and "🎮" lines in the user's comment and the thumbnail in image messages.
