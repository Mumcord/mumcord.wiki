# Mumcord

Mumcord is a modern, Discord-style desktop voice chat client for gaming groups and online communities. It is built with Rust, Tauri 2 and React/TypeScript.

Website: **[mumcord.app](https://mumcord.app)** (source: [mumcord-www](https://github.com/ToBee94/mumcord-www))

Mumcord speaks the Mumble protocol. It is **compatible with Mumble**, but **not affiliated with or endorsed by the Mumble project**.

![Mumcord main window](https://raw.githubusercontent.com/ToBee94/mumcord/main/docs/images/screenshots/main-dark.png)

## What it is

- **A pure client.** It works with unmodified, standard Mumble servers (murmur / mumble-server). Nothing needs to be installed or changed on the server.
- **Server versions:** Mumble 1.4 and newer are fully supported. Older servers connect on a best-effort basis; features they lack (for example following channels) are hidden.
- **Platforms:** Linux (X11 and Wayland), Windows 10/11 and macOS.

## Highlights

- Discord-style window: server bar, channel list, chat and member list.
- Read text channels without joining them, by following them. Message notifications in-app or on the desktop.
- Built for big servers: search with Ctrl+K, avatar stacks, tested with 1000 people.
- AI noise suppression, echo cancellation and automatic gain, on by default.
- Push-to-talk with keyboard keys and mouse buttons, including on Wayland.
- Identity (client certificate) kept in your system's secure storage.
- English, Spanish and German interface; light and dark themes.
- Window overlay, in-game overlay (Linux Vulkan layer, Windows graphics hook) and "Now gaming" status (in development; Linux and Windows only – no overlay on macOS).
- Built with accessibility in mind (WCAG 2.2 AA is the target).

## Status

**Early development (alpha, Epic 1).** Expect missing features and rough edges. Builds are unsigned, so Windows and macOS show a security warning on first start. Epic 1 is delivered in four stages: stage 1a (everyday client) is released as v0.1.0 (alpha), v0.1.1 adds the music quality switch, and stage 1b (chat features: code highlighting, formatting toolbar, link previews, YouTube/Twitch/Spotify cards, external images with an image viewer, GIF favorites, @mentions, music quality, Now playing) is released as v0.2.0. Stage 1c (in-game: window overlay, Now gaming status, quick settings built; in-game overlay and positional audio in progress) and stage 1d (Mumcord-to-Mumcord and people: Mumcord badge and multi-image drop built; history sync, friends and profile redesign planned) are being built and will be released together as v0.3.0. Epics 2 to 6 (multi-server read-along with shareable themes, comfort, admin, release and auto-update, GIF search) come later. See [Roadmap](Roadmap) and [Features](Features).

## Where to go next

| I want to... | Page |
|---|---|
| See what Mumcord can do | [Features](Features) |
| See what is built, next and later | [Roadmap](Roadmap) |
| Try a test build | [Installation](Installation) |
| Fix a problem (push-to-talk, overlay, dropping images, keyring, certificates) | [Troubleshooting](Troubleshooting) |
| Build it from source | [Building](Building) |
| Contribute code | [Development](Development) |
| Write a spec or build one with the project's Claude Code skills | [Spec and Dev Workflow](Spec-and-Dev-Workflow) |
| Run the tests | [Testing](Testing) |
| Understand how it works inside | [Architecture](Architecture) |

Source code and issues: <https://github.com/ToBee94/mumcord>
