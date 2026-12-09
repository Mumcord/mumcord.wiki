# Roadmap

Status of what is built, what is next and what comes later. The roadmap is a proposal from `specs/01-foundation-specification.md` (section 14) and may change. Everything stays client-only: nothing on the server is ever required or modified.

| Status | Meaning |
|---|---|
| **Built** | Available in current builds |
| **In progress** | Specified, currently being built |
| **Later** | Planned for a later epic, not yet specified in detail |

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
| 3 | Comfort and polish | Built in 0.5.0, see below |
| 3.1 | Plugin system | Built in 0.6.0, see below |
| 4.1 | Camera sharing and plugin platform 1.1 | Built in 0.7.0, see below |
| 4 | Admin features | Built in 0.7.0 to 0.8.0, see below ([overview #247](https://github.com/Mumcord/mumcord/issues/247)) |
| 5 | Android and iOS app | Mumcord Mobile 0.1.0 is out: Android on Google Play and as an APK, iPhone through TestFlight; the App Store version is in review ([overview #228](https://github.com/Mumcord/mumcord/issues/228)) |
| 6 | Release and distribution | Opt-in crash reports, store/package listings and app store publishing: Flathub ([#178](https://github.com/Mumcord/mumcord/issues/178)), Google Play, App Store and F-Droid ([#245](https://github.com/Mumcord/mumcord/issues/245)) |
| Future | Later ideas | GIF search from the chat input and other ideas without a schedule |

## Built: 0.4.4 and Epic 3 (0.5.0)

0.4.4 brought lighter GIFs, copy and save for text and images, code block buttons, a Clear cache button, history sync that respects deleted history and real-time audio scheduling.

0.5.0 delivers Epic 3 (comfort and polish) in full: see [Epic 3: Comfort and polish](Epic-3-Comfort-and-Polish). Highlights:

- [Public server browser](Server-Browser) and import from the official Mumble client
- [Notification centre, Do Not Disturb and the full tray menu](Notifications-and-Do-Not-Disturb)
- [Blocking and private message rules](Blocking-and-Private-Messages)
- [Global hotkeys, whisper and shout](Hotkeys-and-Whisper)
- [Channel audio profiles, low-latency mode and the voice quality panel](Channel-Audio-Profiles)
- [Community relay (mumpeer)](Community-Relay)
- [Redesigned settings and setup wizard](Settings-and-Setup-Wizard)
- [Watch party and screen sharing in the main window](Watch-Party-and-Screen-Share), with pop-out and Full HD
- [In-app updates](Updates), a licences window and a new logo

## Built: Epic 3.1 (0.6.0) and 0.6.1

0.6.0 delivers Epic 3.1, the [plugin system](Plugins): plugins in a sealed sandbox, installed from a signed registry or third-party repositories, with automatic updates and a kill switch, plus the official plugins Poll, Dice roller, Echolings, Mumbot Music and EVE Fit. It also brings the Rich and Classic sound themes and a start screen. The plugin crates (`mumcord-plugin-sdk`, `mumcord-plugins` and the `mumcord-plugin` command-line tool) are on crates.io.

0.6.1 ([milestone](https://github.com/Mumcord/mumcord/milestone/10)) fixes plugins crashing Mumcord on macOS, gives screen share sound its own volume, replaces the frosted-glass menus with solid ones (the setting is now called **Film grain**), makes Classic the default sound theme and signs Windows releases with a Certum certificate. See [Features](Features#new-in-061).

## Built: 0.7.0

0.7.0 brought camera sharing (Epic 4.1) and the plugin platform 1.1 ([Plugins](Plugins)).

- **[Cameras](Cameras):** cameras through the community relay, a camera room with up to 9 cameras, blur and background images, tray and hotkey control.
- **Screen sharing upgrade:** start dialog, AV1 and VP9 with automatic encoder choice, relay broadcast to many viewers, shared sound. See [Watch party and screen sharing](Watch-Party-and-Screen-Share).
- **Plugin API 1.1:** stage, side panel, dialogs and Apps menu items, sounds, files and pictures, game data through the relay, and a security score for unofficial plugins.
- **Files in chat** through the relay.

0.7.1 added crash reports and diagnostics. 0.7.2 added the first admin tools beyond kick and ban, the activity feed and default hotkeys.

## Built: Epic 4 (0.7.0 to 0.8.0) and FreeBSD

Epic 4, admin features, was delivered step by step: kick and ban with the ban list in 0.7.0, moving people, server mute and deafen, channel management, channel passwords and channel permissions in 0.7.2, and registered users, admin chat commands, a clearer Permissions tab and drag and drop of channels in 0.8.0. See [Server administration](Server-Administration). Everything works with unmodified Mumble servers and only shows what your rights on the server allow.

0.8.0 also adds FreeBSD 15.x (amd64) as a platform with a `.pkg`, two macOS downloads (Apple Silicon and Intel), an update channel for release candidates, notification choices per kind of activity, a rich text editor for profile comments and channel descriptions, channel mentions with `#`, and Aaron, a guide who tours new users through the main window. See [Features](Features#new-in-080).

## Built: 0.9.0

0.9.0 (2026-11-15) is the first release of the groundwork for the phone apps (Epic 5) and of better diagnostics. See [Features](Features#new-in-090).

- **Diagnostics on Linux:** crash reports say what ended Mumcord, frozen windows and real-time audio overruns leave reports.
- **FreeBSD:** an install script next to the `.pkg`.
- **Security:** whispers are bound to the people you chose, not to a name; patched `ammonia` and `rsa` libraries.
- **Under the hood:** video codecs from the open-source `hwcodec` crate, the protocol library `mumble-client-protocol` on crates.io, Rust 1.97 as the minimum, and engine support for the Android and iOS apps (external audio, whisper to exact people, the "Send to your phone" transfer format, not yet visible in releases).

## Built: 0.10.0

0.10.0 makes Mumcord easier to install and keep up to date on Linux and FreeBSD and adds several everyday features. See [Features](Features#new-in-0100).

- **Distribution:** a signed [package repository](Package-Repository) for APT, DNF, zypper, pacman and FreeBSD `pkg`; the install script asks how to install, and the update dialog shows the package-manager command.
- **Voice and servers:** the Always on talk mode, Back to previous channel, access tokens, DNS SRV records and an option to forget local mutes at start.
- **Languages:** Simplified Chinese, for 25 UI languages; the Italian translation reviewed by a native speaker.
- **Phone apps groundwork:** "Send to your phone…" hands identities and servers to the Mumcord Android app (now released as Mumcord Mobile, see [Installation](Installation#phone-app-mumcord-mobile)).
- **Under the hood:** camera background effects from the open-source `bgmatte` crate (planned as 0.9.1, shipped in 0.10.0), faster screen sharing and a Raspberry Pi 4 display fix.

## Built: 0.11.0

0.11.0 adds listening, reading and recording features and opens Mumcord to scripts and Mumble plugins. Released as [0.11.0](https://github.com/Mumcord/mumcord/releases/tag/v0.11.0); see [Features](Features#new-in-0110).

- **Voice:** [listening to other channels](Listening-to-Channels) with a volume each and automatic lowering, [call recording](Call-Recording), a positional audio viewer and hotkeys (Beta), and keeping other apps' sound out of the microphone on Linux with PipeWire (Beta).
- **Chat:** history sync that pages further back, travels over direct connections and works with history bots; message search; editing and deleting your own messages; [read aloud](Read-Aloud).
- **Servers and admins:** menu entries and messages from server scripts, the Mumble 1.6 ban choice and a notice for outdated Mumbot or Mumpeer.
- **Integration:** [remote control](Remote-Control) with `mumcord rpc` and D-Bus, [Mumble plugins](Plugins#mumble-plugins-beta) (Beta) and game plugins in their own helper process.
- **Changed:** Intel and AMD processors need SSE4.2; the plugin SDK uses Bovnar 2.2.

## Built: 0.12.0

0.12.0 makes everyday voice and chat more comfortable. Released as [0.12.0](https://github.com/Mumcord/mumcord/releases/tag/v0.12.0); see [Features](Features#new-in-0120).

- **Voice:** [lowering other apps while people talk](Lowering-Other-Apps) on Linux and Windows, [keeping other apps' sound out of the microphone](Other-Apps-Sound-in-Microphone) now also on Windows and macOS (Beta), and voice marked as real-time traffic so it stays smooth during big downloads.
- **Chat:** an [emoji picker and reactions](Emoji-and-Reactions); clicking a notification opens the message.
- **Languages:** ten new UI languages, for 37 in total.
- **Integration:** Mumble plugins can receive key presses made in the Mumcord window.
- **Security:** wasmtime 51.0.1 for the plugin sandbox.

## Not scheduled

Later candidates, not scheduled (Epic future): GIF search. The phone apps (Epic 5) are out as Mumcord Mobile 0.1.0 and keep growing in their own repository, [mumcord-mobile](https://github.com/Mumcord/mumcord-mobile). A web version is not planned. On macOS there is no overlay at all.
