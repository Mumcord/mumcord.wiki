# Mumcord

Mumcord is a modern desktop voice chat client for gaming groups and online communities. It is built with Rust, Tauri 2 and React/TypeScript.

Website: **[mumcord.app](https://mumcord.app)** (source: [mumcord-www](https://github.com/Mumcord/mumcord-www))

Mumcord speaks the Mumble protocol. It is **compatible with Mumble**, but **not affiliated with or endorsed by the Mumble project**.

![Mumcord main window](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/main-dark.png)

## What it is

- **A pure client.** It works with unmodified, standard Mumble servers (murmur / mumble-server). Nothing needs to be installed or changed on the server.
- **Server versions:** Mumble 1.4 and newer are fully supported. Older servers connect on a best-effort basis; features they lack (for example following channels) are hidden.
- **Platforms:** Linux (X11 and Wayland), Windows 10/11 and macOS.

## Highlights

- Main window: server bar, channel list, chat and member list.
- Read text channels without joining them, by following them. Message notifications in-app or on the desktop.
- Built for big servers: search with Ctrl+K, avatar stacks, tested with 1000 people.
- AI noise suppression, echo cancellation and automatic gain, on by default.
- Push-to-talk with keyboard keys and mouse buttons, including on Wayland.
- Identity (client certificate) kept in your system's secure storage.
- All 24 official EU languages; light and dark themes.
- In-game overlay on Linux (including Steam/Proton), window overlay and "Now gaming" status. The Windows in-game overlay comes later; there is no overlay on macOS.
- Friends, full profiles with a private note, chat history sync between Mumcord clients and full-size images.
- Beta: positional audio, game plugins and full-size images.
- Built with accessibility in mind (WCAG 2.2 AA is the target).

## Status

**Early development (alpha, Epic 1).** Expect missing features and rough edges. macOS builds are signed and notarized since 0.4.1; Windows builds are still unsigned and show a security warning on first start (see [Privacy and code signing](Privacy-and-Code-Signing)). Epic 1 is delivered in four stages: stage 1a (everyday client) is released as v0.1.0 (alpha), v0.1.1 adds the music quality switch, stage 1b (chat features) is released as v0.2.0, and stages 1c (in-game: window overlay, in-game overlay on Linux, Now gaming, quick settings, positional audio, settings search, accessibility switches) and 1d (Mumcord-to-Mumcord and people: person menu, full profile, friends, history sync, full-size images, 24 languages, privacy step) are released as **v0.3.0**; hotfix **v0.3.1** fixes Music quality packets and chat links on Linux. Epic 2 is released as 0.4.0 with fix releases up to **0.4.3** (message cards, packet inspector, no lost messages on disconnect, image paste fixes). **0.4.4 is upcoming (in development, not released yet)**: faster GIFs, copy and save for text and images, code block buttons and language highlighting, a Clear cache button, history sync that respects deleted history and real-time audio scheduling. Epic 3 (comfort and polish) is planned; see [Epic 3](Epic-3-Comfort-and-Polish). Epics 2 to 6 (multi-server read-along with shareable themes, comfort, admin, release and auto-update, GIF search) come later. See [Roadmap](Roadmap) and [Features](Features).

## Where to go next

| I want to... | Page |
|---|---|
| See what Mumcord can do | [Features](Features) |
| See what is built, next and later | [Roadmap](Roadmap) |
| See what Epic 1 (stages 1a to 1d) delivered | [Epic 1: Foundation](Epic-1-Foundation) |
| See what is in Epic 2 (released as 0.4.0, fixes up to 0.4.3; 0.4.4 is upcoming) | [Epic 2: Multi-server and themes](Epic-2-Multi-Server-and-Themes) |
| See the planned Epic 3 (comfort and polish) with mockups | [Epic 3: Comfort and polish](Epic-3-Comfort-and-Polish) |
| Post status messages as cards | [Message cards](Message-Cards) |
| Try a test build | [Installation](Installation) |
| Fix a problem (push-to-talk, overlay, dropping images, keyring, certificates) | [Troubleshooting](Troubleshooting) |
| Read about privacy and code signing | [Privacy and code signing](Privacy-and-Code-Signing) |
| Build it from source | [Building](Building) |
| Contribute code | [Development](Development) |
| Write a spec or build one with the project's Claude Code skills | [Spec and Dev Workflow](Spec-and-Dev-Workflow) |
| Run the tests | [Testing](Testing) |
| Understand how it works inside | [Architecture](Architecture) |
| Write a bot or integration that talks to Mumcord clients | [Plugin data protocol](Plugin-Data-Protocol) |

Source code and issues: <https://github.com/Mumcord/mumcord>
