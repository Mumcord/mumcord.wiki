# Roadmap

Status of what is built, what is next and what comes later. The roadmap is a proposal from `specs/01-foundation-specification.md` (section 14) and may change. Everything stays client-only: nothing on the server is ever required or modified.

| Status | Meaning |
|---|---|
| **Built** | Available in current builds |
| **In progress** | Specified, currently being built |
| **Later** | Planned for a later epic, not yet specified in detail |
| **Planned** | Tracked as a GitHub issue in the Epic 3 milestone; not started |

## Built: Epic 1, stage 1a (everyday client)

Released as v0.1.0 (alpha). The complete everyday client: connection and certificate trust, channels and chat, follow channels, voice with push-to-talk and noise suppression, avatars, tray, message notifications, themes and three languages. v0.1.1 adds the music quality switch. Both are on the [Releases page](https://github.com/Mumcord/mumcord/releases). See [Features](Features) for the full list.

## Built: Epic 1, stage 1b (chat features)

Released as v0.2.0 (AGPL-3.0; earlier versions were MIT). Richer chat, with external content handled privately. Link previews and external images share one privacy switch (on by default; switchable in the first-start wizard and in settings; no previews for private or LAN addresses). See [Features](Features).
- Code highlighting and a formatting toolbar with shortcuts; link previews; YouTube, Twitch and Spotify cards (players load only after a click); external images inline, with an image viewer with zoom.
- GIF links with a favorites list, labeled "via GIPHY" or "via Tenor". There is no GIF search in this stage; search is planned for later (Epic future).
- Dismiss (x) on cards with cache clean-up after a set number of days and optional automatic chat history deletion.
- @mentions with autocomplete, ping sound and switches; manual voice activation threshold; "Now playing" status (Linux and Windows, not macOS).
- Inline play limits differ per platform (some players only play after opening them).

## Built: Epic 1, stages 1c and 1d (in-game, Mumcord to Mumcord and people)

Released together as v0.3.0. Hotfix **v0.3.1** followed: Music quality packets now fit Mumble's size limit (#7), and chat links open again on Linux (#9).

**Stage 1c (in-game)**
- **In-game overlay on Linux** (Vulkan layer in the style of MangoHud, OpenGL fallback; Steam and Proton supported). Per game, global Off/On switch, optional auto start, first-start wizard choice, anti-cheat blocklist off by default.
- **Window overlay:** a transparent, click-through, always-on-top window showing who is talking, with corner placement, move mode, size and opacity.
- **"Now gaming" status** with Steam picture and play time, and "Join game" for Steam games that support `+connect`.
- **Quick settings** with a collapsible Beta group, **settings search** with a sticky sidebar, and **accessibility switches**.
- **Positional audio** (Beta, off by default) via Mumble Link and the official **game plugins** (Beta); a "3D" icon shows who currently sends positions.

**Stage 1d (Mumcord to Mumcord and people)**
- **Person menu** with icons and "Join channel"; full profile with a private note; **friends** by certificate hash, shown in the right-hand column with online state and location.
- **Member column** with collapsible "In <channel>" and "In other channels" sections and a "Server overview" label.
- **Chat history sync** between Mumcord clients (7 days / 500 messages, channel messages only, marked "from X's history", on by default and switchable).
- **Full-size images** on demand (Beta), with separate switches for sending and receiving.
- **24 official EU languages** and a **privacy step** in the first-start wizard.
- Mumcord badge, several images per message, double-click for a private chat.

**Beta:** positional audio, game plugins and full-size images. **Coming later:** the Windows in-game overlay (see Epic 2). There is no overlay of any kind on macOS.

All of this works with unmodified servers; nothing is installed on the server.

## Built: Epic 2 (multi-server, themes, watch party, screen sharing)

Released as 0.4.0, with fix releases 0.4.1 to 0.4.3. 0.4.3 adds message cards, the packet inspector, image paste fixes, no lost messages on disconnect, a new Linux installer, per-release SBOMs and all five library crates on crates.io. See [Epic 2](Epic-2-Multi-Server-and-Themes). The table below keeps the original scope for reference; what is not yet done (for example the Windows in-game overlay) is listed there.

## Later: Epics 2 to 6 and Epic future

| Epic | Title | Scope |
|---|---|---|
| 2 | Multi-server read-along + shareable themes | Connect to several servers at once and read along on all of them; custom themes with colour settings and presets, shareable as a config string that shows a theme preview card in the chat with one-click import; carried over from Epic 1 (not in v0.3.0): Windows in-game overlay (graphics hook), in-game overlay colours on HDR10 screens, overlay on top of borderless-fullscreen games, in-game overlay with Flatpak Steam, a "Now gaming" join target from the Mumble Link game context, cancelling a running full-size image transfer, "Join channel" for friends on another connected server, and checking the game plugins with real games so positional audio, plugins and full-size images can leave Beta. Also planned: connection quality of other people and yourself (ping, packet loss, bandwidth) in the person menu and profile, with an optional signal icon; styled dropdowns that match the theme everywhere; settings inputs aligned consistently on the right; a slim progress bar under a chat image while its full-size version loads; full-size images sent over direct peer-to-peer connections between Mumcord users (IPv6, router port mapping or the local network; no STUN or other external server), with fallback to the current transfer and a settings switch to turn direct connections off; only the in-game overlay stays, the window overlay is removed completely; a fix for games crashing when Mumcord closes while the in-game overlay is on. At the end of Epic 2, both as Beta: YouTube watch party (watch a video in sync in a channel) and screen sharing between Mumcord users (needs a direct connection) |
| 3 | Comfort and polish | Planned, see the list below |
| 4 | Admin features | Permission-aware admin actions, channel management, channel passwords, ACL and group editor, kick and ban with ban list, moving users, registered users, server-side mute/deafen, local audit log ([overview #247](https://github.com/Mumcord/mumcord/issues/247)) |
| 5 | Android and iOS app | Mumcord on phones and tablets: TestFlight and APK builds first ([overview #228](https://github.com/Mumcord/mumcord/issues/228)) |
| 6 | Release and distribution | Signed installers, opt-in crash reports, store/package listings and app store publishing: Flathub ([#178](https://github.com/Mumcord/mumcord/issues/178)), Google Play, App Store and F-Droid ([#245](https://github.com/Mumcord/mumcord/issues/245)) |
| Future | Later ideas | GIF search from the chat input and other ideas without a schedule |

## Upcoming: 0.4.4

Not released yet. Fixes and polish on `main`: lighter GIFs, copy for text and images, code block buttons and highlighting, Clear cache, history sync that respects deleted history, real-time audio scheduling with audio health counters, and new CI checks. Planned for 0.4.4 but not merged: licences window ([#138](https://github.com/Mumcord/mumcord/issues/138)), release integrity check ([#144](https://github.com/Mumcord/mumcord/issues/144)), in-app changelog ([#145](https://github.com/Mumcord/mumcord/issues/145)), audio health rating ([#152](https://github.com/Mumcord/mumcord/issues/152)). See [Epic 2](Epic-2-Multi-Server-and-Themes#044-upcoming-in-development).

## Planned: Epic 3 (comfort and polish, milestone 0.5.0)

Message cards (#72) and the hidden packet inspector (#60) shipped in 0.4.3 (see below); nothing else here is built yet. Details and mockups for every item: [Epic 3: Comfort and polish](Epic-3-Comfort-and-Polish). The items are tracked in the "Epic 3" milestone; the overview is [#63](https://github.com/Mumcord/mumcord/issues/63). Everything stays client-only.

| Item | Issue |
|---|---|
| Global hotkeys beyond push-to-talk | [#64](https://github.com/Mumcord/mumcord/issues/64) |
| Full tray menu | [#65](https://github.com/Mumcord/mumcord/issues/65) |
| Import from the official Mumble client | [#66](https://github.com/Mumcord/mumcord/issues/66) |
| Whisper and shout | [#67](https://github.com/Mumcord/mumcord/issues/67) |
| Public server browser | [#68](https://github.com/Mumcord/mumcord/issues/68) |
| Do Not Disturb mode | [#69](https://github.com/Mumcord/mumcord/issues/69) |
| @all and @channel mentions | [#70](https://github.com/Mumcord/mumcord/issues/70) |
| Block users | [#140](https://github.com/Mumcord/mumcord/issues/140) |
| Only accept private messages from friends | [#141](https://github.com/Mumcord/mumcord/issues/141) |
| Notification centre | [#143](https://github.com/Mumcord/mumcord/issues/143) |
| Server info panel | [#147](https://github.com/Mumcord/mumcord/issues/147) |
| Identity manager | [#148](https://github.com/Mumcord/mumcord/issues/148) |
| Run the setup wizard again | [#149](https://github.com/Mumcord/mumcord/issues/149) |
| Redesigned add/edit server dialog | [#151](https://github.com/Mumcord/mumcord/issues/151) |
| Quick input/output device switching | [#153](https://github.com/Mumcord/mumcord/issues/153) |
| Disconnect button menu (leave voice or disconnect) | [#154](https://github.com/Mumcord/mumcord/issues/154) |
| Connection info quick panel | [#155](https://github.com/Mumcord/mumcord/issues/155) |
| Low-latency mode | [#156](https://github.com/Mumcord/mumcord/issues/156) |
| Channel password labels | [#146](https://github.com/Mumcord/mumcord/issues/146) |
| mumpeer relay for peer-to-peer connections (a fallback when no direct connection is possible, and a way to hide IP addresses); a separate, optional project: [Mumcord/mumpeer](https://github.com/Mumcord/mumpeer) | [#62](https://github.com/Mumcord/mumcord/issues/62) |

Shipped in 0.4.3: [Message cards](Message-Cards) ([#72](https://github.com/Mumcord/mumcord/issues/72); sending them through the webhook bot is tracked in [mumbot #13](https://github.com/Mumcord/mumbot/issues/13)) and the hidden [Packet inspector](Packet-Inspector) ([#60](https://github.com/Mumcord/mumcord/issues/60)).

Later candidates, not scheduled (Epic future): GIF search and recording. Mobile apps are Epic 5. A web version is not planned. On macOS there is no overlay at all.
