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

## Built: Epic 1, stage 1b (chat features)

Released as v0.2.0 (AGPL-3.0; earlier versions were MIT). Richer chat, with external content handled privately. Link previews and external images share one privacy switch (on by default; switchable in the first-start wizard and in settings; no previews for private or LAN addresses). See [Features](Features).
- Code highlighting and a formatting toolbar with shortcuts; link previews; YouTube, Twitch and Spotify cards (players load only after a click); external images inline, with an image viewer with zoom.
- GIF links with a favorites list, labeled "via GIPHY" or "via Tenor". There is no GIF search in this stage; search is Epic 6.
- Dismiss (x) on cards with cache clean-up after a set number of days and optional automatic chat history deletion.
- @mentions with autocomplete, ping sound and switches; manual voice activation threshold; "Now playing" status (Linux and Windows, not macOS).
- Inline play limits differ per platform (some players only play after opening them).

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

**Quick settings**
- Right-click the gear button for quick settings.

## Next: Epic 1, stage 1d (Mumcord to Mumcord and people)

**Chat history sync** between Mumcord clients (spec section 4.10)
- Clients exchange availability summaries per channel and time range, and use content hashes to avoid duplicates and to request only missing messages (delta requests).
- Only messages older than your join time (or, for followed channels, your follow time) are shared: at most 7 days and 500 messages, channel messages only.
- Synced messages are marked "from X's history" because the server did not deliver them.
- Sharing is on by default and can be switched off in the first-start wizard and in settings.
- Messages stay in the correct order with a stable scroll position, and a "Jump to newest" button appears when you are reading older messages.

**People**
- **Mumcord badge** next to people who use Mumcord.
- Double-click a person to open a private chat; a pinned person card offers "Private message" and "Full profile".
- **Profile redesign.**
- **Friends:** identified by certificate hash, with online state. Private chat history with friends is kept across servers and renames.

**Images**
- Reliable image drop and paste with a preview before sending, several images in one message, and compression.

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
