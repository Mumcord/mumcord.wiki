# Mumcord

Mumcord is a modern desktop voice chat client for gaming groups and online communities. It is built with Rust, Tauri 2 and React/TypeScript.

Website: **[mumcord.app](https://mumcord.app)** (source: [mumcord-www](https://github.com/Mumcord/mumcord-www))

Mumcord speaks the Mumble protocol. It is **compatible with Mumble**, but **not affiliated with or endorsed by the Mumble project**.

![Mumcord main window](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/main-dark.png)

## What it is

- **A pure client.** It works with unmodified, standard Mumble servers (murmur / mumble-server). Nothing needs to be installed or changed on the server.
- **Server versions:** Mumble 1.4 and newer are fully supported. Older servers connect on a best-effort basis; features they lack (for example following channels) are hidden.
- **Platforms:** Linux (X11 and Wayland, x86_64 and ARM64, including Raspberry Pi 4), Windows 10/11, macOS (Apple Silicon and Intel) and, since 0.8.0, FreeBSD 15.x (amd64). Since 0.10.0 Linux and FreeBSD can install from a signed [package repository](Package-Repository). For phones there is the separate app Mumcord Mobile (Android, iPhone): see [Installation](Installation#phone-app-mumcord-mobile).

## Highlights

- Main window: server bar, channel list, chat and member list.
- Read text channels without joining them, by following them. Message notifications in-app or on the desktop.
- Built for big servers: search with Ctrl+K, avatar stacks, tested with 1000 people.
- AI noise suppression, echo cancellation and automatic gain, on by default.
- Push-to-talk with keyboard keys and mouse buttons, including on Wayland, voice activation or Always on.
- Identity (client certificate) kept in your system's secure storage.
- 37 languages: all 24 official EU languages, Bosnian, Simplified Chinese, Traditional Chinese (Hong Kong and Taiwan), Hindi, Icelandic, Japanese, Korean, Norwegian Bokmål, Serbian, Turkish, Ukrainian and Klingon; light and dark themes.
- In-game overlay on Linux (including Steam/Proton), window overlay and "Now gaming" status. The Windows in-game overlay comes later; there is no overlay on macOS.
- Friends, full profiles with a private note, chat history sync between Mumcord clients and full-size images.
- **Since 0.12.0:** [lowering other apps while people talk](Lowering-Other-Apps), [emoji and reactions](Emoji-and-Reactions), [keeping other apps' sound out of the microphone](Other-Apps-Sound-in-Microphone) on Windows and macOS too, Mumble plugins that receive key presses, and notifications that open the right chat.
- **Since 0.11.0:** [read aloud](Read-Aloud), [call recording](Call-Recording), [listening to other channels](Listening-to-Channels), message search, editing and deleting your own messages, [Mumble plugins](Plugins#mumble-plugins-beta) and [remote control](Remote-Control) from scripts and desktop shortcuts.
- **Cameras (since 0.7.0):** share your camera in the voice channel through the relay, with blur and background images. See [Cameras](Cameras).
- [Plugins](Plugins): polls, dice, a pet, a music-bot remote and EVE Online fits, from a signed registry.
- [Server administration](Server-Administration): channels, permissions and groups, bans, registered users and admin chat commands, shown only where your rights allow it (Epic 4, completed in 0.8.0).
- Beta: positional audio (with its viewer), game plugins, Mumble plugins, keeping other apps' sound out of the microphone, and full-size images.
- Built with accessibility in mind (WCAG 2.2 AA is the target).

## Status

**Early development (alpha).** Expect rough edges. **Mumcord Mobile 0.1.0**, the phone app for Android and iPhone, is available: see [Installation](Installation#phone-app-mumcord-mobile). **[0.12.0](https://github.com/Mumcord/mumcord/releases/tag/v0.12.0)** brought lowering other apps while people talk, keeping other apps' sound out of the microphone on Windows and macOS, an emoji picker and message reactions, ten new languages (37 in total), key presses for Mumble plugins, notifications that open the right chat and smoother voice during big downloads: see [Features](Features#new-in-0120). **[0.11.0](https://github.com/Mumcord/mumcord/releases/tag/v0.11.0)** brought read aloud, call recording, listening to other channels, a positional audio viewer, history sync that reaches further back with message search, editing and deleting your own messages, Mumble plugins, server actions and remote control: see [Features](Features#new-in-0110). **0.10.0**, followed by the fix release 0.10.1, brought a signed [package repository](Package-Repository) for Linux and FreeBSD, an install script that asks how to install, the Always on talk mode, a Back to previous channel hotkey, access tokens, DNS SRV records and Simplified Chinese: see [Features](Features#new-in-0100). **0.9.0** (2026-11-15) brought crash and freeze reports on Linux that show what happened, an install script for FreeBSD, the open-source `hwcodec` video codecs and whispers that reach only the people you chose: see [Features](Features#new-in-090). **0.8.0** completed Epic 4 ([server administration](Server-Administration)) and adds FreeBSD 15.x, two macOS downloads (Apple Silicon and Intel), an update channel for release candidates and more: see [Features](Features#new-in-080). Earlier, **0.6.0** delivered Epic 3.1: [plugins](Plugins) with five official plugins (Poll, Dice roller, Echolings, Mumbot Music, EVE Fit) and sound themes. **0.6.1** follows with fixes: plugins on macOS, a separate screen share volume, solid menus (the setting is now **Film grain**), Classic sounds by default and code-signed Windows builds. **0.7.0** added [camera sharing](Cameras) (Epic 4.1), a [plugin platform](Plugins) with API 1.1, a security score for unofficial plugins and a screen sharing upgrade. Earlier: Epic 1 (v0.1.0 to v0.3.1), Epic 2 (0.4.0 to 0.4.4: multi-server, themes, message cards, packet inspector) and Epic 3 (0.5.0: server browser, notifications, hotkeys, community relay, in-app updates and more). macOS builds are signed and notarized since 0.4.1; Windows builds are signed from 0.6.1 on (see [Privacy and code signing](Privacy-and-Code-Signing)). See [Roadmap](Roadmap) and [Features](Features).

## Where to go next

| I want to... | Page |
|---|---|
| See what Mumcord can do | [Features](Features) |
| See what is built, next and later | [Roadmap](Roadmap) |
| See what Epic 1 (stages 1a to 1d) delivered | [Epic 1: Foundation](Epic-1-Foundation) |
| See what is in Epic 2 (released as 0.4.0, fixes up to 0.4.4) | [Epic 2: Multi-server and themes](Epic-2-Multi-Server-and-Themes) |
| See what Epic 3 (comfort and polish, 0.5.0) delivered | [Epic 3: Comfort and polish](Epic-3-Comfort-and-Polish) |
| Add polls, dice, pets and more, or run a plugin made for Mumble | [Plugins](Plugins) |
| Update Mumcord | [Updates](Updates) |
| Find a server | [Public server browser](Server-Browser) |
| Handle notifications and Do Not Disturb | [Notifications and Do Not Disturb](Notifications-and-Do-Not-Disturb) |
| Control who can message me, block people | [Blocking and private messages](Blocking-and-Private-Messages) |
| Set hotkeys, whisper and shout | [Hotkeys and whisper](Hotkeys-and-Whisper) |
| Make music and games quieter while people talk | [Lowering other apps](Lowering-Other-Apps) |
| Keep music from my speakers out of my microphone | [Other apps' sound in your microphone](Other-Apps-Sound-in-Microphone) |
| Use emoji and react to messages | [Emoji and reactions](Emoji-and-Reactions) |
| Hear another channel without leaving mine | [Listening to channels](Listening-to-Channels) |
| Have messages read out loud | [Read aloud](Read-Aloud) |
| Record a call or a podcast | [Call recording](Call-Recording) |
| Mute or push-to-talk from a script, a button box or a Wayland desktop shortcut | [Remote control](Remote-Control) |
| Set audio per channel, low latency | [Channel audio profiles](Channel-Audio-Profiles) |
| Hide my IP address, use a relay | [Community relay](Community-Relay) |
| Use settings, the wizard, import from Mumble | [Settings and setup wizard](Settings-and-Setup-Wizard) |
| Watch videos together or share my screen | [Watch party and screen sharing](Watch-Party-and-Screen-Share) |
| Share my camera, use a blurred or custom background | [Cameras](Cameras) |
| Manage channels, permissions, bans and registered users on a server | [Server administration](Server-Administration) |
| Post status messages as cards | [Message cards](Message-Cards) |
| Install Mumcord | [Installation](Installation) |
| Get Mumcord on my phone (Android, iPhone) | [Installation](Installation#phone-app-mumcord-mobile) |
| Get updates through apt, dnf, zypper, pacman or pkg | [Package repository](Package-Repository) |
| Fix a problem (push-to-talk, overlay, dropping images, keyring, certificates, plugins) | [Troubleshooting](Troubleshooting) |
| Read about privacy and code signing | [Privacy and code signing](Privacy-and-Code-Signing) |
| Build it from source | [Building](Building) |
| Contribute code | [Development](Development) |
| Know which branch to use | [Branches and releases](Branches-and-Releases) |
| Write a spec or build one with the project's Claude Code skills | [Spec and Dev Workflow](Spec-and-Dev-Workflow) |
| Run the tests | [Testing](Testing) |
| Understand how it works inside | [Architecture](Architecture) |
| Write a bot or integration that talks to Mumcord clients | [Plugin data protocol](Plugin-Data-Protocol) |

Source code and issues: <https://github.com/Mumcord/mumcord>
