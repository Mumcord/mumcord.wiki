# Features

![Mumcord main window, dark theme](https://raw.githubusercontent.com/ToBee94/mumcord/epic-1/docs/images/screenshots/main-dark.png)

What Mumcord can do today (Epic 1, stage 1a) and what is planned. Items marked **Planned** are not available yet.

## Servers and connection

- Saved servers appear as icons in the server bar. Add one with "+" using address, port (default 64738), username and optional password, or paste a `mumble://` link. Servers can be edited, reordered and removed.
- Server passwords are stored in your system's secure storage, never in plain files.
- Open `mumble://` links from a browser or another app: Mumcord starts, offers to save the server and joins the channel from the link.
- Certificate trust on first use: you see the server certificate's fingerprint and decide whether to trust it. If a trusted server's certificate changes later, a clear warning blocks the connection until you decide.
- Automatic reconnect with a "reconnecting" bar. After an automatic reconnect Mumcord restores your channel, your mute/deafen state and your followed channels.
- A fresh connect is **read-only**: you land in the default channel, muted and deafened. Chat works; you join voice by joining a channel on purpose. When you join, Mumcord restores your last mute and deafen setting.
- After a restart, Mumcord offers a prompt above the chat to rejoin the voice channel you were in last on that server.
- A Disconnect button in the user panel leaves the server.
- One server connected at a time. **Planned (Epic 2):** several servers at once to read along on all of them.

## Channels and chat

- Collapsible channel tree with people under their channel. Each person has an avatar (or a colored circle with their initials) that gets a green ring while they talk, plus mute/deafen icons.
- Single-click a channel to read its chat without joining. Double-click (or "Join") to enter its voice.
- **Follow channels:** follow any channel to receive its messages without being in it. Followed channels show unread badges. This needs a server 1.4 or newer; on older servers the feature is hidden.
- Member list with avatar, name, talking state and registered/unregistered marker. People who only listen to a channel appear in the member list, not in the channel tree.
- Per-person volume (0-200 %) and local mute, remembered by the person's certificate and re-applied when they come back, even after a rename.
- Text chat in channels and private messages, with formatting, links and small inline images. Everything from the server is sanitized; links open in your system browser only after a click.
- Write with Markdown shortcuts (bold, italic, code, links); paste or drop images, which are scaled to the server's size limit.
- Local chat history, with "Clear history" and a per-server "Save history" switch.
- Server registration from the user menu, with a plain-language explanation and an "Export identity" shortcut.

## Voice and audio

- Voice activation (default) or push-to-talk.
- Noise suppression (AI-based), echo cancellation and automatic input gain; each can be switched off in settings.
- Device selection without reconnecting, live level meter and a microphone test that plays your own voice back.
- Automatic audio quality: the highest bitrate the server allows, lowered when packet loss rises and raised again when it recovers. Adaptive jitter buffer for low delay on stable connections.
- Encrypted UDP voice with automatic fallback to TCP tunnelling.
- Self mute and self deafen (deafen implies mute); others see these states.
- Short, subtle notification sounds (someone joins/leaves your channel, mute/deafen, new message in a followed channel or private chat), toggled per event. No text-to-speech.

### Push-to-talk

- Works while another app is focused. Keys and mouse buttons (such as side buttons) are supported.
- Windows, macOS and X11: native support. On macOS the system asks for the Accessibility permission.
- **Linux Wayland:**
  - Keyboard push-to-talk uses the desktop's global-shortcuts portal. On KDE a portal dialog appears to confirm the shortcut.
  - Portals cannot capture mouse buttons. The setting "Allow mouse buttons (requires input group)" reads mouse devices directly. It is off by default and needs membership of the `input` group.
  - If your desktop offers no global-shortcuts portal, keyboard push-to-talk is shown as unavailable and voice activation is suggested.
  - The switch **"Compatibility mode (like TeamSpeak)"** runs Mumcord through the desktop's X11 compatibility layer, so push-to-talk works without a desktop dialog and without the `input` group. It is less isolated than the modern way, and takes effect after a restart.
- See [Troubleshooting](Troubleshooting) for the exact steps.

## Identity and certificates

- A first-start wizard (about a minute): identity, microphone, talk mode.
- Create a new identity (self-signed client certificate) or import an existing PKCS#12 file, for example one exported from the official Mumble client.
- Your identity lives in the OS secure storage. Export it (password-protected PKCS#12) or import it any time from settings. Back it up: it is your registered identity on servers.

## Avatars and profile

- Show other people's avatars; set your own avatar and profile comment.
- Optional default avatar that is sent once to new servers automatically.
- Servers keep avatars only for registered users. For unregistered users Mumcord remembers your avatar per server and sends it again on each connect, and shows a short hint explaining this.

## Window, tray and notifications

- Tray icon showing connection and talk state, with Show, Mute, Deafen and Quit.
- Closing the window while connected asks once whether to minimize to tray or quit, with "Remember my choice".
- **Planned (Epic 3):** full tray menu, desktop notifications, global hotkeys beyond push-to-talk.

## Look, languages and accessibility

- Themes follow the system setting; dark is the default design and light is fully supported, with a manual override.
- Languages: English, Spanish, German. Defaults to your OS language and switches without a restart.
- Accessibility target is WCAG 2.2 AA: keyboard operation, screen-reader labels, system theme and scaling respected.

## Diagnostics and privacy

- "Save diagnostic file" writes app version, OS, audio devices, connection statistics and recent log lines. It contains no chat contents, passwords, certificates or personal data.
- No telemetry and no automatic crash reports.

## Platforms

Linux (X11 and Wayland; KDE and GNOME tested), Windows 10/11, macOS (current and previous major version). Builds are unsigned: AppImage, Windows installer and a universal DMG (Apple Silicon and Intel). See [Installation](Installation).

## Coming soon

Specified and being built, not available yet:

- Star buttons to follow channels directly in the channel list, and a "follow all" action.
- Avatar stack for collapsed and crowded channels.
- Channel description and welcome message pinned in the chat.
- In-app and desktop notifications for new messages.
- Option to start Mumcord at login.
- Highlight of the channel you are in by voice.

## Planned

| When | What |
|---|---|
| Epic 1, stage 1b | Positional audio via Mumble Link and the official Mumble game plugins; overlay as a floating, transparent on-top window |
| Epic 2 | Multi-server read-along (connect to several servers at once) |
| Epic 3 | Comfort and polish: global hotkeys beyond push-to-talk, full tray menu, desktop notifications, import from the official client, whisper/shout, public server browser |
| Epic 4 | Admin features: ACL/permission editing, bans, channel management |
| Epic 5 | Release and distribution: signed installers, auto-update, opt-in crash reports |

The roadmap is a proposal in `specs/01-foundation-specification.md` (section 14) and may change. Mobile apps and a web version are not planned for now. Nothing server-side will ever be required.
