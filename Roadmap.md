# Roadmap

Status of what is built, what is next and what comes later. The roadmap is a proposal from `specs/01-foundation-specification.md` (section 14) and may change. Everything stays client-only: nothing on the server is ever required or modified.

| Status | Meaning |
|---|---|
| **Built** | Available in current builds |
| **In progress** | Specified, currently being built |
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

## In progress: Epic 1, stage 1c (in-game features)

Stage 1c and stage 1d together make up the next release, **v0.3.0**. Stage 1c is partly built on the development branch but not released yet.

**Built so far (not released yet)**
- **Window overlay:** a transparent, click-through, always-on-top window showing who is talking. Corner placement, a move mode, size and opacity, and an on/off switch in the tray and in quick settings. On KDE Wayland a helper offers a one-click KWin window rule, a shortcut to KDE's window rules, or compatibility mode. There is a separate Overlay settings page.
- **"Now gaming" status:** detects Steam and a list of known games, shows a controller icon, the Steam picture and play time. "Join game" works for Steam games that support `+connect`.
- **Quick settings:** click the gear button for link previews, Now playing, Now gaming, overlay, theme, edit profile, register on server and all settings.
- **@mention chips** with hover, click and right-click actions.
- **Pinned person card** with icon buttons (private message, full profile).
- **Design:** less rounded cards and panels; sharper sent images.
- **Drag and drop fixes:** image drops attach reliably.

**In progress**
- **In-game overlay:** shows who is talking inside the game. Linux: a Vulkan layer in the style of MangoHud, with an OpenGL fallback. Windows: a graphics hook in the style of Discord's overlay. It is set per game, with a global Off/On switch, can start automatically, and is offered in the first-start wizard with an example screenshot. An anti-cheat blocklist is off by default.
- **Settings search**, a sticky settings sidebar and Accessibility switches.

**Not on macOS:** there is no overlay of any kind on macOS (neither window nor in-game).

**Last in this stage: positional audio**
- Optional (off by default). Voices of people who share position data in the same game are placed in 3D around you, with distance attenuation and configurable min/max distance.
- Position sources: the Mumble Link shared-memory interface and the official Mumble game plugins, which can be enabled individually. A notice explains that some anti-cheat systems may flag memory-reading plugins.
- Settings show which game or plugin currently delivers positions.

## In progress: Epic 1, stage 1d (Mumcord to Mumcord and people)

Released together with stage 1c as v0.3.0. Partly started.

**Built so far (not released yet)**
- **Mumcord badge** next to people who use Mumcord, including your own entry.
- Double-click a person to open a private chat; a click pins the person card.
- **Several images** by drop or paste, with a preview tray before sending.

**Planned**
- **Chat history sync** between Mumcord clients (spec section 4.10): clients exchange availability summaries per channel and time range, and use content hashes to avoid duplicates and request only missing messages. Only messages older than your join time (or follow time for followed channels) are shared: at most 7 days and 500 messages, channel messages only. Synced messages are marked "from X's history". Sharing is on by default and can be switched off in the wizard and in settings. Correct ordering, stable scroll position, and a "Jump to newest" button.
- **Thumbnails** in chat, with the full image loaded on demand.
- **Profile redesign.**
- **Friends:** identified by certificate hash, with online state. Private chat history with friends is kept across servers and renames.

All of this works with unmodified servers; nothing is installed on the server.

## Later: Epics 2 to 6

| Epic | Title | Scope |
|---|---|---|
| 2 | Multi-server read-along + shareable themes | Connect to several servers at once and read along on all of them; custom themes with colour settings and presets, shareable as a config string that shows a theme preview card in the chat with one-click import |
| 3 | Comfort and polish | Global hotkeys beyond push-to-talk, full tray menu, import from the official Mumble client, whisper/shout, public server browser |
| 4 | Admin features | ACL/permission editing, bans, channel management |
| 5 | Release and distribution | Signed installers, auto-update, opt-in crash reports, store/package listings |
| 6 | GIF search | Search for GIFs from the chat input |

Later candidates, not scheduled: mobile apps (Android/iOS) and recording. A web version is not planned. On macOS there is no overlay at all.
