# Roadmap

Status of what is built, what is next and what comes later. The roadmap is a proposal from `specs/01-foundation-specification.md` (section 14) and may change. Everything stays client-only: nothing on the server is ever required or modified.

| Status | Meaning |
|---|---|
| **Built** | Available in current builds |
| **In progress** | Specified, currently being built |
| **Next** | Specified, built after the stage in progress |
| **Later** | Planned for a later epic, not yet specified in detail |

## Built: Epic 1, stage 1a (everyday client)

Released as v0.1.0 (alpha). The complete everyday client: connection and certificate trust, channels and chat, follow channels, voice with push-to-talk and noise suppression, avatars, tray, message notifications, themes and three languages. v0.1.1 adds the music quality switch. Both are on the [Releases page](https://github.com/ToBee94/mumcord/releases). See [Features](Features) for the full list.

## In progress: Epic 1, stage 1b (chat features, nearly done)

Richer chat, with external content handled privately. Link previews and external images share one privacy switch (on by default; switchable in the first-start wizard and in settings; no previews for private or LAN addresses). Most of this stage is already built on the development branch; see [Features](Features).
- **Built:** code highlighting and a formatting toolbar with shortcuts; link previews; YouTube and Twitch cards (player loads only after a click); external images inline; dismiss (x) on cards with cache clean-up after a set number of days and optional automatic chat history deletion; @mentions with autocomplete, ping sound and switches; music quality switch; manual voice activation threshold; "Now playing" status (Linux and Windows, not macOS).
- **Still being finished:** Spotify cards, the image viewer with zoom, and GIF links with favorites. Inline play limits differ per platform (some players only play after opening them).
- **GIFs:** GIF links and a favorites list. There is no GIF search in this stage; search is Epic 6.

## Next: Epic 1, stage 1c (in-game features)

**Positional audio**
- Optional (off by default). Voices of people who share position data in the same game are placed in 3D around you, with distance attenuation and configurable min/max distance.
- Position sources: the Mumble Link shared-memory interface and the official Mumble game plugins, which can be enabled individually. A notice explains that some anti-cheat systems may flag memory-reading plugins.
- Settings show which game or plugin currently delivers positions.

**Overlay**
- A separate, transparent, click-through, always-on-top window showing who is talking (avatar and name), optionally the whole current channel. It does not hook into games.
- Position, size, opacity and content are configurable; toggle it from the tray or settings.
- Where the desktop does not allow staying on top, or a game runs in exclusive fullscreen, settings explain the limitation.

**Now gaming**
- Share the game you are playing as a status, with a best-effort "Join game" (Steam).

## Next: Epic 1, stage 1d (Mumcord to Mumcord and people)

- **Chat history sync:** Mumcord clients share recent channel history with each other (last 7 days, up to 500 messages, channel messages only). Synced messages are marked as unverified because the server did not deliver them. Sharing is on by default and can be switched off in the first-start wizard and in settings.
- **Mumcord badge** next to people who use Mumcord.
- **People interactions:** double-click a person to open a private chat; a pinned person card offers "Private message" and "Full profile".
- **Profile redesign.**
- **Friends:** identified by certificate hash, with online state. Private chat history with friends is kept across servers and renames.

All of this works with unmodified servers; nothing is installed on the server.

## Later: Epics 2 to 6

| Epic | Title | Scope |
|---|---|---|
| 2 | Multi-server read-along + themes | Connect to several servers at once and read along on all of them; custom themes with colour settings and presets, shareable as a config string that shows a theme preview card in the chat with one-click import |
| 3 | Comfort and polish | Global hotkeys beyond push-to-talk, full tray menu, import from the official Mumble client, whisper/shout, public server browser |
| 4 | Admin features | ACL/permission editing, bans, channel management |
| 5 | Release and distribution | Signed installers, auto-update, opt-in crash reports, store/package listings |
| 6 | GIF search | Search for GIFs from the chat input |

Later candidates, not scheduled: mobile apps (Android/iOS) and recording. A web version is not planned. Exclusive-fullscreen in-game overlays via game hooking are out of scope.
