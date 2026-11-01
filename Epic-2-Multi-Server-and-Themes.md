# Epic 2: Multi-server, themes and polish

**Status: Released in [0.4.0](https://github.com/Mumcord/mumcord/releases/tag/v0.4.0).** Everything marked Done below is in that release; see the [changelog](https://github.com/Mumcord/mumcord/blob/main/CHANGELOG.md) for the full list. Watch party and screen sharing are still **Beta**. A fix release, 0.4.1, followed (see the end of this page).

Like everything in Mumcord, this stays client-only and works with unmodified Mumble servers.

![Several servers in the server bar](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/server-bar-multi.png)

## Servers and connections

| Feature | Status |
|---|---|
| **Several servers at once:** up to five (configurable from 1 to 15); talk on one, read, write and get notifications on all. Friends on another server can be joined with one click. | Done |
| **Password retry:** when a server or account password is wrong, a dialog opens on that server where you can type a new one, optionally save it, and connect again. | Done |
| **Connection quality:** ping, packet loss and bandwidth for yourself and others, with an optional signal icon for weak connections. The details are collapsed by default and open from a "Connection" row in the person menu and profile card. | Done |
| **Per-person settings:** volume, local mute and note for a person sit in a collapsible "Settings for (name)" section of the profile card. | Done |
| **Big servers:** calmer talking indicators, a "Syncing big server" state, switches to hide empty channels and show talking people first. | Done |
| **Listeners inline:** people who only listen to a channel are shown in the normal member list with a small ear icon instead of a separate group. | Done |

## Themes and look

| Feature | Status |
|---|---|
| **Dark and light version for every theme.** The Dark / Light / System switch picks which version is shown. | Done |
| **Theme picker:** every theme is a round gradient swatch. Presets come first, your own themes follow under "Your themes", and a "+" circle starts a new one. | Done |
| **Saved themes:** own and imported themes can be saved, renamed and deleted. | Done |
| **Theme editor:** opens as a dialog with a Light and a Dark colour column and a Preview button to try the theme across the whole app before saving. | Done |
| **Shareable themes:** a theme can be shared as a text string that appears as a preview card in chat with one-click import (both versions are included). | Done |
| **New look:** styling in line with the website, styled dropdowns and a consistent settings layout. | Done |
| **Translations** of all new texts in the other 23 languages. | Done |

## Chat

| Feature | Status |
|---|---|
| **Replies:** a Reply action on every message. The sent message starts with a short quote, so official Mumble clients show it readably too. | Done |
| **Reply = mention:** a reply to your own message counts as a mention (sound, notification, badge). | Done |
| **Quote shortcut:** a line starting with "> " becomes a quote block; there is also a Quote button in the formatting toolbar. Emoticons like `>_>` stay plain text. | Done |
| **Avatar at the top** of tall messages, plus a **sticky banner** that keeps the sender's avatar and name visible while you scroll through a long message. | Done |
| **Link menu:** right-click a link for "Copy link" and "Open link". | Done |
| **Instant send feedback:** the input clears at once and the message shows greyed out until confirmed; on failure it offers Retry / Delete and keeps your text. | Done |
| **Dismissible welcome message and channel description,** remembered per server and channel; they return when the text changes. | Done |
| **Apps menu** next to the image button in the composer: "Share screen" and "Watch together". This is the only place to start a share. | Done |

## Audio

| Feature | Status |
|---|---|
| **Bitrate slider** in Settings, Audio: from 16 kbit/s up to the highest value the server and protocol allow (shown next to the slider). | Done |
| **Auto-ducking:** video and screen-share sound is lowered while people talk, with a switch and a level slider in Settings, Audio. | Done |

## Overlay

| Feature | Status |
|---|---|
| **Windows in-game overlay** as a separate click-through window over the game (no injection, works with anti-cheat games; exclusive fullscreen hides it). The old window overlay is removed. | Done |
| **OpenGL games on Linux:** a ready-to-copy Steam launch option with a stable library path, for games that do not use Vulkan. | Done |
| HDR colours, borderless-fullscreen games, Flatpak Steam, fix for games crashing when Mumcord closes. | Done |

## Watch party and screen sharing (Beta)

| Feature | Status |
|---|---|
| **Watch party:** watch a YouTube video in sync in a channel. It starts paused at 0:00, has a shared playlist everyone can add to, and newcomers are told about a running party within about two seconds. | Done |
| **Loopback player:** YouTube blocks the app's internal address, so Mumcord plays videos from a tiny page served only on your own computer (127.0.0.1, random port and token). Twitch is untested. | Done |
| **Floating widgets (replaced in 0.5.0):** a watched share or party first opened in a widget inside the window. Since 0.5.0 both open in the main column, with an optional pop-out window. See [Watch party and screen sharing](Watch-Party-and-Screen-Share). | Replaced |
| **Activity banners:** a slim banner at the top of the channel chat shows a running share or party with a "Watch" / "Join" button. | Done |
| **Activity sounds:** short sounds when a party or share starts, someone joins or leaves, or someone watches your share, each with its own switch. | Done |
| **Sharing warning:** a red "Live" ring on your avatar. Since 0.5.0 the red bar is replaced by a control bar at the top of the chat. | Done |
| **Screen sharing** between Mumcord users (VP9 video, optional sound). Linux X11 and Wayland capture work and were tested with several viewers. Windows and macOS capture are included, with sound of the shared window or app (Windows 10 version 2004 or newer, macOS 13 or newer). | Done |
| **Direct connections** between Mumcord users: encrypted peer-to-peer, asked once before first use, also used for full-size images. | Done |

**Known limit of screen sharing:** without a community relay it needs a direct connection between the two people. Mumcord uses IPv6, router port mapping (UPnP, NAT-PMP, PCP) and the local network, and has no relay of its own. Since 0.5.0 a server's community can run an optional relay (see [Community relay](Community-Relay)). People behind carrier-grade NAT (common on mobile and some home connections) may not get a direct connection; "Watch" is then disabled and the reason is shown.

## Installation and packaging

| Feature | Status |
|---|---|
| **Linux packages:** .deb, .rpm, AUR and AppImage for x86_64 and ARM64, a one-line installer and an opt-in "new version available" hint. | Done |
| **GStreamer packaging:** watch party video needs the GStreamer media plugins on Linux. The .deb, .rpm and AUR packages declare them as dependencies; the AppImage bundles them (about 190 MB). Package names on openSUSE are not verified yet. | Done |
| **Desktop integration:** app-menu entry and `mumble://` handler; the AppImage asks before adding itself to the menu. | Done |

## Epic 1 leftovers

Rich-text comment editor, Linux tray tooltips, "Now gaming" join target, cancelling a running full-size image transfer: done in 0.4.0. Checking the game plugins with real games so the Beta features can leave Beta: planned.

## 0.4.1 (released)

A fix release, mainly for macOS ([release](https://github.com/Mumcord/mumcord/releases/tag/v0.4.1)):

- **Local Network permission:** macOS asks for it, so direct connections and local servers work.
- **Clearer failure reasons** when a connection cannot be made, in the app and in the log.
- **Keychain and microphone prompts** happen at sensible moments instead of repeatedly; each saved secret is read once per session, Mumcord uses fewer keychain items (older ones are merged on first use), and the microphone is opened only when used.
- **Audio device list** shows up even while no audio is running.
- **Signed and notarized macOS builds**, so Gatekeeper no longer warns. Windows is still unsigned.
- **Multi-server prompt fix:** the password and certificate questions of two servers no longer collide.
- Faster CI builds and end-to-end tests.

## 0.4.2 (released)

- **Late joiners:** someone who enters a channel while a screen share or watch party is running now sees it more reliably. The sharer and the party's answering participant send the announcement a second time about 3 seconds later, in case the server dropped the first (see [Flow-Screen-Share](Flow-Screen-Share) and [Flow-Watch-Party](Flow-Watch-Party)).
- **Keychain prompts on macOS after an update:** a denied or failed keychain read is no longer repeated for every server list refresh, notification or reconnect; the identity is read once per session.
- **YouTube in the Linux AppImage:** the AppImage now ships the Opus audio parser, so watch party videos no longer show "This video can't be played in your browser".

See the [release](https://github.com/Mumcord/mumcord/releases/tag/v0.4.2).

## 0.4.3 (released)

- **New Linux installer look** and an offer to install gst-libav (H.264 video) when it is missing; see [Installation](Installation#one-line-installer).
- **Message cards:** bots and people can post a compact status card; see [Message cards](Message-Cards).
- **Packet inspector:** a hidden debugging window for Mumcord's plugin data; see [Packet inspector](Packet-Inspector).
- **Image paste:** images from screenshot tools such as Spectacle and image files copied in the file manager can be pasted into the message input.
- **No lost messages:** disconnecting, removing a server or quitting right after sending no longer loses the last message; the connection sends what is queued first (at most 2 seconds).
- **Connection banner:** the "couldn't connect" banner hides after 60 seconds or with its close button.
- **Build-time versions:** release builds show the tag's version, other builds `dev~...`; see [Building](Building#versions).
- **Software bill of materials** per package type with every release, and third-party notices generated by CI.
- **Libraries on crates.io:** the protocol, codec, audio, store and direct-connection libraries are all published at 0.4.3 and with every release after it (see [Architecture](Architecture#crates-on-cratesio)).

See the [release](https://github.com/Mumcord/mumcord/releases/tag/v0.4.3).

## 0.4.4 (upcoming, in development)

Not released yet. What is on `main` today:

- **Lighter GIFs:** large GIPHY GIFs no longer slow the app down. The chat shows GIPHY's downsized GIF instead of the full-size WebP, cached GIFs are fetched again in the lighter format, and hovering a large GIF no longer keeps a CPU core busy.
- **Pasting copied image data** (a Spectacle screenshot, "Copy image" in a browser) attaches the image again on Linux.
- **Copy selected text:** Copy is the first entry of the chat's right-click menu, and Ctrl+C copies the same plain text. The selection stays highlighted while the menu is open.
- **Right-click an image** in the chat: Copy image, Save image, Copy image address and Open in image viewer.
- **Code blocks:** Copy and Download buttons, and highlighting for the language written after the fence (many new languages, plus hex dumps). The language travels in a marker that standard Mumble servers pass through.
- **Clear cache** in Settings, Privacy, with the size of each cache.
- **Compact chat layout:** the theme card no longer overlaps its thumbnail, and cards and image transfer bars no longer shift left.
- **Deleted history stays deleted:** history sync no longer brings back messages you cleared (see [History sync](Flow-History-Sync#history-you-deleted)).
- **Real-time audio:** capture and playback threads ask the system for real-time scheduling so voice survives heavy CPU load; connection info and the diagnostic file show audio health counters. Known issue: [#139](https://github.com/Mumcord/mumcord/issues/139) (a crash with the real-time capture thread on Linux, open).
- **Copy buttons on Linux** now work through the app's own clipboard access.
- **CI:** workflow and script linting, dependency checks, a weekly audit (see [Testing](Testing#ci-workflows)).
- **Planned for 0.4.4, not merged yet:** a licences window ([#138](https://github.com/Mumcord/mumcord/issues/138), PR #142), a check that published releases are never changed ([#144](https://github.com/Mumcord/mumcord/issues/144)), the changelog inside the app ([#145](https://github.com/Mumcord/mumcord/issues/145)) and a collapsible audio health rating in connection info ([#152](https://github.com/Mumcord/mumcord/issues/152)).

See [Roadmap](Roadmap) for later epics (Epic 3 is planned, not started: see [Epic 3](Epic-3-Comfort-and-Polish)) and [Epic 1](Epic-1-Foundation) for the base.
