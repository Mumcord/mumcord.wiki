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
- Built with accessibility in mind (WCAG 2.2 AA is the target).

## Status

**Early development (alpha, Epic 1).** Expect missing features and rough edges. Builds are unsigned, so Windows and macOS show a security warning on first start. Epic 1 is delivered in four stages: stage 1a (everyday client) is released as v0.1.0 (alpha), and v0.1.1 adds the music quality switch; stage 1b (chat features: code highlighting, formatting toolbar, link previews, YouTube/Twitch cards, external images, @mentions, music quality, Now playing) is nearly done, with Spotify cards, the image viewer and GIF favorites still in progress; stage 1c (in-game: positional audio, overlay, Now gaming status) and stage 1d (Mumcord-to-Mumcord and people: history sync, Mumcord badge, person card, friends) come next. Epics 2 to 6 (multi-server read-along, comfort, admin, release and auto-update, GIF search) come later. See [Roadmap](Roadmap) and [Features](Features).

## Where to go next

| I want to... | Page |
|---|---|
| See what Mumcord can do | [Features](Features) |
| See what is built, next and later | [Roadmap](Roadmap) |
| Try a test build | [Installation](Installation) |
| Fix a problem (push-to-talk, keyring, certificates) | [Troubleshooting](Troubleshooting) |
| Build it from source | [Building](Building) |
| Contribute code | [Development](Development) |
| Write a spec or build one with the project's Claude Code skills | [Spec and Dev Workflow](Spec-and-Dev-Workflow) |
| Run the tests | [Testing](Testing) |
| Understand how it works inside | [Architecture](Architecture) |

Source code and issues: <https://github.com/ToBee94/mumcord>
