# Roadmap

Status of what is built, what is next and what comes later. The roadmap is a proposal from `specs/01-foundation-specification.md` (section 14) and may change. Everything stays client-only: nothing on the server is ever required or modified.

| Status | Meaning |
|---|---|
| **Built** | Available in current builds |
| **In progress** | Specified, currently being built |
| **Next** | Specified, built after the stage in progress |
| **Later** | Planned for a later epic, not yet specified in detail |

## Built: Epic 1, stage 1a (everyday client)

Released as v0.1.0 (alpha). The complete everyday client: connection and certificate trust, channels and chat, follow channels, voice with push-to-talk and noise suppression, avatars, tray, message notifications, themes and three languages. See [Features](Features) for the full list.

## In progress: Epic 1, stage 1b (chat features)

Richer chat, with external content handled privately. Link previews and external images share one privacy switch.
- **Link previews:** links get a card with title, description, image and "Open in browser". Mumcord fetches the page metadata itself. On by default; switchable in the first-start wizard and in settings. No previews for private or LAN addresses.
- **YouTube and Twitch:** player cards that load the player only after you click.
- **@mentions:** typing `@` autocompletes names of people on the server. A message that mentions you is highlighted and notifies you even in otherwise quiet channels. Other clients just see plain `@Name`.
- **GIFs via Tenor:** a GIF button opens a Tenor search. The button is hidden in builds without a Tenor API key.
- **Code:** fenced code blocks (optionally with a language) and inline code get syntax highlighting. Other clients see the plain text.
- **Formatting:** a small toolbar plus shortcuts (Ctrl+B bold, Ctrl+I italic, Ctrl+Shift+X strikethrough, Ctrl+E code, Ctrl+K link) that insert Markdown.
- **External images:** images linked in messages are shown inline, controlled by the same privacy switch as link previews (default on; switchable in the first-start wizard and in settings).

## Next: Epic 1, stage 1c (in-game features)

**Positional audio**
- Optional (off by default). Voices of people who share position data in the same game are placed in 3D around you, with distance attenuation and configurable min/max distance.
- Position sources: the Mumble Link shared-memory interface and the official Mumble game plugins, which can be enabled individually. A notice explains that some anti-cheat systems may flag memory-reading plugins.
- Settings show which game or plugin currently delivers positions.

**Overlay**
- A separate, transparent, click-through, always-on-top window showing who is talking (avatar and name), optionally the whole current channel. It does not hook into games.
- Position, size, opacity and content are configurable; toggle it from the tray or settings.
- Where the desktop does not allow staying on top, or a game runs in exclusive fullscreen, settings explain the limitation.

## Later: Epics 2 to 5

| Epic | Title | Scope |
|---|---|---|
| 2 | Multi-server read-along | Connect to several servers at once and read along on all of them |
| 3 | Comfort and polish | Global hotkeys beyond push-to-talk, full tray menu, import from the official Mumble client, whisper/shout, public server browser |
| 4 | Admin features | ACL/permission editing, bans, channel management |
| 5 | Release and distribution | Signed installers, auto-update, opt-in crash reports, store/package listings |

Later candidates, not scheduled: mobile apps (Android/iOS) and recording. A web version is not planned. Exclusive-fullscreen in-game overlays via game hooking are out of scope.
