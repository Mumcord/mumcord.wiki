# Features

![Mumcord main window, dark theme](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/main-dark.png)

What Mumcord can do today (Epic 1, stage 1a released as v0.1.0 alpha, v0.1.1 with the music quality switch, stage 1b chat features as v0.2.0, and stages 1c and 1d as v0.3.0; Epic 2 followed in 0.4.0, 0.5.0 added Epic 3, comfort and polish, and 0.6.0 Epic 3.1, plugins; 0.6.1 is a fix release; 0.7.0 added cameras and the plugin platform 1.1; 0.7.1 and 0.7.2 followed with fixes, admin tools and the activity feed; 0.8.0 completes Epic 4, server administration, and adds FreeBSD; 0.9.0 adds Linux crash and freeze reports and a FreeBSD install script; 0.10.0 adds the package repository, the Always on talk mode, access tokens and Simplified Chinese; 0.11.0 adds read aloud, call recording, listening to other channels, history sync with search, editing and deleting messages, Mumble plugins and remote control; 0.12.0 adds lowering other apps while people talk, emoji and reactions, and ten new languages) and what is planned. Features marked Beta depend on the game and may change.

## New in 0.12.0

Released as [0.12.0](https://github.com/Mumcord/mumcord/releases/tag/v0.12.0).

- **[Lower other apps while people talk](Lowering-Other-Apps):** music, games and browsers get quieter while someone in your voice channel talks and come back smoothly afterwards, like "attenuate other applications" in the official Mumble client. Settings > Voice & Audio > **Other applications**, off by default, with the lowered volume, **Also lower them while I talk** and **Never lower these apps**. Works on Linux (PipeWire or PulseAudio) and Windows; macOS does not allow it.
- **[Keep other apps' sound out of your microphone](Other-Apps-Sound-in-Microphone) on Windows and macOS (Beta):** **Also remove other apps' sound** now also works on Windows 10 and 11 and on macOS 14.2 and newer, where macOS asks once for permission to record system audio.
- **[Emoji and reactions](Emoji-and-Reactions):** an emoji picker in the message field with search in your language, recently used emoji and a skin tone; `:thu` suggests 👍. Emoji look the same on every system. React to chat messages in channels and private chats; other Mumcord users see reactions within a second, and reactions never notify anyone.
- **Ten new languages:** Bosnian (Bosanski), Icelandic (Íslenska), Japanese (日本語), Korean (한국어), Norwegian Bokmål (Norsk bokmål), Serbian (Српски, in the Cyrillic script), Traditional Chinese for Hong Kong (繁體中文（香港）), Traditional Chinese for Taiwan (繁體中文（台灣）), Turkish (Türkçe) and Ukrainian (Українська). Mumcord now speaks 37 languages and picks each of them automatically from your system language. The ten are machine translations that still await a review by native speakers.
- **Mumble plugins receive key presses:** with a plugin's **Keyboard** switch on, it is told about keys you press while the Mumcord window is in front, never while you type in a text field. A keyboard chip in the user panel shows which plugins receive keys. See [Plugins](Plugins#mumble-plugins-beta).
- **Clicking a notification opens the message:** Mumcord comes to the front and shows the chat with the message highlighted, now also on Windows and macOS. See [Notifications](Notifications-and-Do-Not-Disturb#clicking-a-notification).
- **Smoother voice during big downloads:** Mumcord marks its voice as real-time traffic, like the official Mumble client, so your computer and router can send it ahead of large downloads. See [Troubleshooting](Troubleshooting#voice-lags-while-steam-or-a-big-download-runs).
- **Security:** the plugin sandbox runs on wasmtime 51.0.1, which fixes 13 security problems.
- **Fixes:** a camera that stayed black after being turned off and on quickly, messages shown twice by history sync (cleaned up once after the update), small screen shares now fill the viewer in Fit mode, and a readable "Stop watching" button in light themes.

## New in 0.11.0

Released as [0.11.0](https://github.com/Mumcord/mumcord/releases/tag/v0.11.0).

- **[Read aloud](Read-Aloud):** Mumcord can read new messages in your own channel and private messages (or only messages that mention you) out loud with a voice already installed on your system, and, if you like, events such as people joining or leaving your channel. Off by default; nothing leaves your computer. The hotkey **Stop reading aloud** stops it.
- **[Call recording](Call-Recording):** record the call you are in on your own computer, into one Opus or WAV file or one file per person. Everyone on the server sees a REC marker next to your name while you record; nothing is ever uploaded.
- **[Listening to other channels](Listening-to-Channels):** hear another channel's voices without leaving your own, with a volume per listened channel and **Lower while my channel talks**. Works with any Mumble server from 1.4 on.
- **Positional audio viewer (Beta):** a map and a list show where the people you hear are around you in a game ("ahead left, 12 m"). Open it with **Show viewer** in Settings > Gaming & Overlay > Positional audio or from the Beta group of the quick settings. Two new hotkeys, **Toggle positional audio** and **Open positional audio viewer**, work from inside a game; see [Hotkeys](Hotkeys-and-Whisper) and [Positional audio](Positional-audio).
- **Keep other apps' sound out of your microphone (Beta):** with **Also remove other apps' sound** (Settings > Voice & Audio, below **Echo cancellation**, off by default), music, videos and games from your speakers are subtracted from your microphone, not only the voices Mumcord plays. In this version it works on Linux with PipeWire; on other systems the switch says why it is not available. It needs echo cancellation, does not work in low-latency mode and is not needed with headphones.
- **History sync, second version:** **Load earlier messages** pages through a channel's older history instead of stopping after 500 messages. Between two Mumcord 0.11.0 users the messages and pictures travel over the direct or relayed connection that images already use (a page of 500 messages in about a second); otherwise they come the old way. Other people's Mumcord still shares at most its last 7 days; older history comes from a history bot on the server (for example [Mumbot](https://github.com/Mumcord/mumbot)'s history module). A message someone only had from another person's history reads "passed on by ‹name›". See [History sync](Flow-History-Sync).
- **Search messages:** the magnifier in the chat header searches this device's messages from 3 characters on, in channels and private chats. In a channel, **Also search ‹bot›'s history** asks the server's history bot too, only when you click it or press Enter, because the words then leave your computer (to history bots only, never to other people's Mumcord).
- **Edit and delete your own messages:** hover or focus your message for **Edit** and **Delete** (also in the right-click menu; the up arrow in an empty message field edits your last message). Editing is possible for 24 hours and shows "(edited)"; deleting leaves "Message deleted". Other Mumcord 0.11.0 users see the change, also after being offline; people on the official Mumble client or an older Mumcord keep the first version. A deleted message never comes back through history sync.
- **Mumble plugins (Beta):** plugins written for the official Mumble client, installed only from a file you choose, each in its own helper process. They are **not sandboxed**, off by default, and can do more only with their own switches. See [Plugins](Plugins#mumble-plugins-beta).
- **Game plugins in their own helper process:** a faulty game plugin can no longer close Mumcord. New or changed plugin files ask for your confirmation first; plugins you had turned on keep working.
- **Server actions and server messages:** entries that a server's script adds to the person, channel and server menus appear under **Server actions**, and messages the server itself sends appear as from "Server", as in the official Mumble client.
- **For admins:** on Mumble 1.6 servers a ban can cover the certificate and IP address, the IP address only, or the certificate only, and admins see a notice when the server's Mumbot or Mumpeer is outdated. See [Server administration](Server-Administration).
- **[Remote control](Remote-Control):** `mumcord rpc mute`, `togglemute`, `starttalking` and the other commands of the official Mumble client, plus D-Bus on Linux and FreeBSD, control the running Mumcord from desktop shortcuts, button boxes and scripts. Off by default. This gives Sway, Hyprland and other Wayland desktops without global shortcuts a mute key and push-to-talk.
- **Changed:** on Intel and AMD processors Mumcord now needs SSE4.2 (Intel Core i from 2008 on, AMD from Bulldozer, 2011, on; see [Troubleshooting](Troubleshooting#illegal-instruction-at-start)). The plugin SDK moves to Bovnar 2.2 without changes for plugins. On Linux the fallback tray icon no longer uses the deprecated AppIndicator library.
- **Fixes:** a Windows crash a few seconds after a screen share started, messages shown twice by history sync when the other person's clock was off, and folder sharing right after start.

## New in 0.10.0

- **[Package repository](Package-Repository) for Linux and FreeBSD:** Debian, Ubuntu and Mint (APT), Fedora (DNF), openSUSE (zypper), Arch (pacman) and FreeBSD 15.x (`pkg`) can add `packages.mumcord.app` once and then get every stable release with their normal updates. Packages and repository metadata are signed with a dedicated Mumcord key.
- **Install script asks how to install:** from the package repository (the default where supported), as a downloaded package, or as an AppImage; `--method repo|package|appimage` chooses without asking, and `--uninstall` also removes the repository setup. See [Installation](Installation#one-line-installer).
- **Update dialog with the right command:** installed from the repository, the [update dialog](Updates) shows the package-manager command (for example `sudo apt update && sudo apt install --only-upgrade mumcord`) instead of pointing to the release page.
- **"Always on" talk mode:** next to voice activation and push-to-talk, Settings > Voice & Audio and the quick settings offer a mode that sends your microphone all the time, like Mumble's "Continuous". Muting or deafening yourself still stops sending, and importing from Mumble keeps a "Continuous" setting.
- **Back to previous channel:** a hotkey and an entry in each server's menu take you back to the channel you were in before, even if someone moved you. See [Hotkeys](Hotkeys-and-Whisper).
- **Access tokens:** the server dialog's **Passwords & tokens** tab stores the tokens a server owner gives you (for a role or a private channel) in your system's secure storage. See [Settings](Settings-and-Setup-Wizard#servers-and-identity).
- **DNS SRV records:** a server that publishes `_mumble._tcp.<domain>` can be joined with just the domain, like in the official Mumble client.
- **Simplified Chinese (简体中文):** the UI now comes in 25 languages. It is picked automatically on Chinese (China, Singapore or Simplified script) systems. Thanks to [zenggetothere](https://github.com/zenggetothere) for the translation.
- **Forget local mutes on start:** an optional switch in Settings > Chat & Notifications clears your local mutes each time Mumcord starts; off by default.
- **Kicks and bans in the activity log:** "{name} was kicked by {name}" or "was banned by {name}" instead of a plain "disconnected".
- **Send to your phone…:** Settings > Account & Identity can hand identities and, optionally, your server list to the Mumcord Android app through QR codes and an 8-digit code, without any network transfer. The app is released as Mumcord Mobile: see [Installation](Installation#phone-app-mumcord-mobile).
- **Slimmer scrollbars** in the theme's colours, beside the content instead of on top of menus, popovers and dialogs; they show while you scroll or point at them.
- **Raspberry Pi 4:** the window no longer renders as horizontal stripes on Raspberry Pi OS with WebKitGTK 2.54. See [Installation](Installation#raspberry-pi-4).
- **Screen sharing** holds its frame rate better: less CPU on Wayland and for large desktops on every platform, more frames per second on FreeBSD, and FreeBSD no longer runs out of memory while watching a share. A likely cause of Windows screen-share crashes is fixed.
- **Italian translation** reviewed by a native speaker.
- **Under the hood:** camera background effects now come from the open-source `bgmatte` crate (no change in behaviour), and security updates for the noise suppression model loader and several libraries.

## New in 0.9.0

- **Crash reports on Linux** say what ended Mumcord when it closed without shutting down (`ended by:` line with what the system journal recorded). A frozen window (no answer for about 8 seconds) leaves a "freeze" report with the stacks of all threads, and an audio thread that overruns its real-time budget leaves a report marked as a real-time overrun. They contain code locations and thread names only. See Settings > Crash reports.
- **FreeBSD install script:** on FreeBSD 15.x (amd64), `fetch -qo - https://github.com/Mumcord/mumcord/releases/latest/download/install.sh | sh` installs the release's `.pkg`, see [Installation](Installation#freebsd).
- **Whispers reach only the people you chose.** A whisper target is no longer matched by name each time, so someone who took over a name cannot hear a whisper meant for somebody else.
- **No endless reconnecting** to a server that accepts the login and closes the connection right away (as standard Mumble servers do for a banned certificate): such short connections now count as failed attempts.
- **Fixes:** a Windows freeze after a camera that delivered no picture; embedded YouTube, Twitch, Spotify and SoundCloud players and the watch party stayed black on Windows since 0.8.0; Linux no longer vanishes without a crash dialog on a very busy computer, and the window no longer freezes when PipeWire stops responding while you hang up.
- **Under the hood:** screen-share and camera video codecs now come from the open-source `hwcodec` crate (no change in behaviour), the Mumble protocol library is the separate crate `mumble-client-protocol`, and the engine gained groundwork for the Android and iOS apps. "Send to your phone" is built but not shown in releases yet.

## New in 0.8.0

- **[FreeBSD 15.x (amd64)](Installation#freebsd):** a `.pkg` that installs with `pkg add` and updates with `pkg upgrade`. Camera, the in-game overlay, screen-share sound and the window picker are not available there.
- **macOS in two downloads:** one for Apple Silicon and one for Intel, each about half the size of the former universal app. See [Installation](Installation#macos).
- **[Server administration](Server-Administration):** registered users, admin commands in the chat box (`/kick`, `/ban`, `/move` and more), a clearer Permissions tab and drag and drop of channels in the channel tree. This completes Epic 4, which began in 0.7.0.
- **Drag channels:** drop a channel onto another one to move it there with all its sub-channels and the people in them, or between two channels to change the order. Works with every standard Mumble server.
- **Update channel:** Settings > Updates can offer release candidates, early builds of the next version. See [Updates](Updates#update-channel).
- **Notifications per kind:** new messages and each kind of activity (screen share, watch party, plugin activity, plugin events, people connecting, leaving or moving) have their own choice of Off, In-app, System or Both, in Settings > Notifications and in a new step of the setup wizard. Existing profiles keep how they were notified so far. See [Notifications and Do Not Disturb](Notifications-and-Do-Not-Disturb).
- **Activity history only when you want it:** the switch **Keep activity history after a restart** (Settings > Activity history, and the wizard's Features step) is off by default; turning it off deletes what was saved.
- **Rich text editor** for your profile comment and channel descriptions: bold, italic, underline, strikethrough, text colour, links, images, lists and a Source view. A meter shows how much room is left under the server's limit. Other Mumble clients see the same formatting.
- **Channel mentions:** typing `#` suggests the server's channels, and `#Channel` in a message becomes a link that offers Join channel, Show in channel list and Copy name. Other Mumble clients see the plain text.
- **Plugin links in chat:** a `mumcord://plugins/<id>` link to an official plugin shows a card with its icon, name and description, and buttons to install, open or see details. The install prompt has an **Allow all** button for the optional permissions. See [Plugins](Plugins).
- **Aaron, the axolotl guide:** a short tour of the main window right after the setup wizard (Back, Next and Skip tour), and tips in the wizard. Settings > About > Tips shows the tour again.
- **Screen share:** the live bar names the shared window, for example "Window · VS Code", on Windows and macOS 15.2 and newer. The title stays on your device.
- **Now playing on macOS:** Mumcord reads the track from the same place as Control Center, so Music, Spotify, browsers and other players work. Covers are not shared on macOS.
- **H.264 videos and AAC sound on every Linux distribution:** the AppImage, the .deb and the .rpm bring their own decoders, so Fedora no longer needs RPM Fusion.
- **Homebrew:** `brew install --cask mumcord/tap/mumcord` on macOS and `brew install mumcord/tap/mumcord` on Linux. See [Installation](Installation#homebrew).
- **Better file sharing format, finding Mumcord users and more stable noise suppression:** file data travels as Bovnar documents (sending to and from 0.7.x keeps working), Mumcord asks a user who has not said hello up to three times, and Advanced (AI) noise suppression switches to Standard by itself when the computer cannot keep up.
- **Translations** reviewed in all 23 languages, with the informal "you" everywhere.
- The members column now opens on the **Activity** tab.
- **Security fixes:** the server dialog's Test no longer sends a saved password to a server whose certificate differs from the trusted one, a malicious server can no longer crash Mumcord with a crafted voice packet or a looping channel list, and saving or attaching files only works with files you picked.

## New in 0.7.1 and 0.7.2

- **0.7.2, admin and moderation:** moving people, server mute and deafen, priority speaker, channel management and channel permissions. See [Server administration](Server-Administration).
- **0.7.2, default shortcuts** in Settings > Hotkeys: Mute / unmute microphone Ctrl+Shift+M, Deafen / undeafen Ctrl+Shift+D, Turn camera on / off Ctrl+Shift+C, Show / hide member column Ctrl+Shift+U and Open quick settings Ctrl+, (Cmd instead of Ctrl on macOS), active while the Mumcord window is in front. See [Hotkeys and whisper](Hotkeys-and-Whisper).
- **0.7.2, activity feed** with an icon per kind of event, notifications for screen shares, watch parties and plugin activity, and a notice when a server's relay changes (with "Trust new relay" and "Details").
- **0.7.1, crash reports and diagnostics:** when Mumcord closes unexpectedly it saves a report on your computer; nothing is sent unless you press Send. Settings > Advanced & Developer lists the reports and has Diagnostics.

## New in 0.7.0

- **[Cameras](Cameras):** share your camera with your voice channel through the community relay, end-to-end encrypted. A camera room above the chat shows up to 9 cameras (Grid or Speaker), with a preview before going live, blur (Light or Strong), 18 built-in backgrounds or your own images, and a "Camera stopped" notice when something ends it.
- **Plugin platform, API 1.1:** plugins can show a stage in the media area, Apps menu items, a side panel and web dialogs, play short sounds and send game data through the relay. See [Plugins](Plugins).
- **Plugin security score:** unofficial plugins show a risk score from 0 to 100 before you install them. See [Plugins](Plugins#security-score-for-unofficial-plugins).
- **Screen sharing upgrade:** a start dialog with quality choices, AV1 and VP9 with automatic encoder choice, one upload for many viewers through the relay, sound sharing, and a Screen sharing tab in Settings. See [Watch party and screen sharing](Watch-Party-and-Screen-Share).
- **Files in chat** through the relay: a paperclip button and dropped files. See [Community relay](Community-Relay).

## New in 0.6.1

- **Screen share sound has its own volume.** The volume slider in a watched screen share now changes only the shared sound, not the sharer's voice, and is remembered per person. See [Watch party and screen sharing](Watch-Party-and-Screen-Share).
- **Solid menus and popovers.** Profile cards, hover cards, context menus and popovers use a solid background instead of frosted glass. The setting **Visual effects (glass, grain)** is now called **Film grain** (Settings > Appearance > Look & layout). See [Themes](Themes).
- **Classic sounds by default.** New profiles start with the Classic sound theme; if you picked Rich, it stays. See [Sounds](#sounds).
- **Plugins on macOS** no longer crash Mumcord when they start.
- **Signed for Windows.** Windows releases are code-signed with a Certum certificate, so SmartScreen shows the publisher. See [Privacy and code signing](Privacy-and-Code-Signing).

## New in 0.6.0

- [Plugins](Plugins): optional add-ons from a signed registry, managed in Settings > Plugins, with five official plugins: Poll, Dice roller, Echolings, Mumbot Music and EVE Fit.
- **Sound themes:** a fuller **Rich** theme next to the familiar **Classic** tones, a goodbye sound when you quit while in voice and a channel-switch sound.
- A **start screen** while Mumcord loads, and a faster start.

## New in 0.5.0

- [Public server browser](Server-Browser) and import from the official Mumble client.
- [Notification centre](Notifications-and-Do-Not-Disturb), Do Not Disturb and a full tray menu.
- [Private message rules, blocking](Blocking-and-Private-Messages) and a Messages overview.
- [Global hotkeys, whisper and shout](Hotkeys-and-Whisper).
- [Channel audio profiles, low-latency mode](Channel-Audio-Profiles) and quick audio popovers.
- [Community relay](Community-Relay) for peer-to-peer features, with an option to hide your IP address.
- [Redesigned settings and setup wizard](Settings-and-Setup-Wizard), identity manager and server info panel.
- [Watch party and screen sharing](Watch-Party-and-Screen-Share) in the main window, with a pop-out window and Full HD sharing.
- [In-app updates](Updates), a licences window and a new logo.
- `@all` and `@channel` mentions, an inline audio player and music cards for links.

## Servers and connection

- Saved servers appear as icons in the server bar. Add one with "+" using address, port (default 64738), username and optional password, or paste a `mumble://` link. Servers can be edited, reordered and removed.
- Server passwords are stored in your system's secure storage, never in plain files.
- Open `mumble://` links from a browser or another app: Mumcord starts, offers to save the server and joins the channel from the link.
- Certificate trust on first use: you see the server certificate's fingerprint and decide whether to trust it. If a trusted server's certificate changes later, a clear warning blocks the connection until you decide.
- Automatic reconnect with a "reconnecting" bar. After an automatic reconnect Mumcord restores your channel, your mute/deafen state and your followed channels.
- A fresh connect is **read-only** by default: you land in the default channel, muted and deafened. Chat works; you join voice by joining a channel on purpose. When you join, Mumcord restores your last mute and deafen setting. The setting **"Connect muted until I join a channel"** (on by default) controls this.
- After a restart, Mumcord offers a prompt above the chat to rejoin the voice channel you were in last on that server.
- The user panel has two rows: your name is never cut off, and the microphone button fills live with your input level. A Disconnect button leaves the server.
- Several servers can be connected at once to read along on all of them; one is your voice server.
- A search button in the server bar opens the [public server browser](Server-Browser).

## Channels and chat

- Collapsible channel tree with people under their channel. Each person has an avatar (or a colored circle with their initials) that gets a green ring while they talk.
- Single-click a channel to read its chat without joining. Double-click (or "Join") to enter its voice. The channel you are in by voice is highlighted, distinct from the channel you are just reading.
- **Avatar stacks:** collapsed channels, and expanded channels with more than 5 people, show a compact stack of avatars on their own line under the channel name (talking people in front, "+N" for the rest, with status badges). The stack adapts to the list width.
- **Follow channels:** every channel row has a star (the "follow eye") to follow or unfollow it, and the server context menu offers **Follow all / Unfollow all channels** (respecting the server's listener limit). You receive followed channels' messages without being in them; they show unread badges. This needs a server 1.4 or newer; on older servers the feature is hidden.
- **Unread counts** also appear for your own channel while its chat is not on screen.
- **Status icons** next to people, each with a tooltip: guest (not registered) or registered, self-muted, self-deafened, server-muted, suppressed (cannot speak in this channel) and muted for you. People you muted locally have a red name.
- **Hover a person** (channel list, member list, chat avatar or name) to see a profile preview next to them; click for the full profile card.
- **Right-click a person** for a menu: view profile, mute for me, volume slider (0-200 %) and private message. The browser's own context menu is suppressed everywhere in the app.
- Per-person volume and local mute are remembered by the person's certificate and re-applied when they come back, even after a rename.
- **Resizable lists:** drag the edges of the channel list and member list (width is remembered).
- Member list with avatar, name, talking state and status icons. People who only listen to a channel appear in the member list, not in the channel tree.
- **Pinned info:** the top of each channel's chat shows a collapsible box with the channel description; the server welcome message is pinned in the root channel.
- **Grouped chat:** each message group has the sender's avatar, name and time, with consecutive messages grouped. Choose **Cozy** (default) or **Compact** display in Settings, Appearance.
- Text chat in channels and private messages, with formatting, links and small inline images. Everything from the server is sanitized; links open in your system browser only after a click.
- Write with Markdown shortcuts (bold, italic, code, links); paste or drop images, which are scaled to the server's size limit.
- Local chat history, with "Clear history" and a per-server "Save history" switch.
- Server registration from the user menu, with a plain-language explanation and an "Export identity" shortcut.

### Chat features (stage 1b)

- **Code:** fenced code blocks (optionally with a language) and inline code are highlighted. Other clients see plain text.
- **Formatting toolbar** with shortcuts (Ctrl+B, Ctrl+I, Ctrl+Shift+X, Ctrl+E, Ctrl+K) that insert Markdown.
- **Link previews:** links get a card with title, description, image and "Open in browser". Mumcord fetches the metadata itself; no previews for private or LAN addresses.
- **YouTube and Twitch cards:** the player loads only after you click. How much plays inline depends on the platform.
- **External images** are shown inline. They share one privacy switch with link previews (default on; wizard and settings).
- **Dismiss (x)** on any preview or card, remembered per message. Cached previews, thumbnails and images are deleted after a set number of days (default 7, Settings, Chat & history, with "Clear now"). Optionally, chat history older than a set number of days is deleted automatically (off by default).
- **@mentions:** typing `@` autocompletes names. A message that mentions you is highlighted and notifies you, with a ping sound; each part has a switch. Other clients see plain `@Name`.
- **Spotify cards:** like YouTube and Twitch, the player loads only after a click.
- **Image viewer** with zoom for inline images.
- **Message cards (0.4.3):** bots and people can post a compact card with a title, a status colour, an icon, formatted text, an image and a link. Official Mumble clients see readable text. See [Message cards](Message-Cards).
- **Added in 0.4.4:**
  - Copy selected text with the right-click menu or Ctrl+C; the selection stays visible while the menu is open.
  - Right-click an image: Copy image, Save image, Copy image address, Open in image viewer (images above 50 MB are refused with a message).
  - Code blocks have Copy and Download buttons and are highlighted in the language written after the fence (for example `sql`, `rust`, `php`, `hex`); the language is kept in a `data-mumcord-lang` marker that standard servers pass through. See `docs/code-blocks.md` in the repository.
  - Large GIPHY GIFs use a lighter rendition, so hovering them no longer costs CPU.
  - Pasting copied image data and files works on Linux AppImage builds.
  - Compact layout fixes for theme cards, message cards and image transfers.
- **Pasting images (0.4.3):** images from the clipboard, including screenshot tools such as Spectacle, and image files copied in the file manager can be pasted into the message input.
- **GIF links with favorites:** GIFs from links are shown inline, labeled "via GIPHY" or "via Tenor", and can be saved to a favorites list. There is no GIF search; that is planned for later (Epic future).

### In-game and people (stages 1c and 1d, v0.3.0)

- **In-game overlay (Linux):** shows who is talking inside the game. A Vulkan layer in the style of MangoHud with an OpenGL fallback; works with Steam games, including Proton. Set per game, with a global Off/On switch, optional auto start and a first-start wizard choice with an example screenshot. An anti-cheat blocklist is off by default.
- **Window overlay:** a transparent, click-through, always-on-top window showing who is talking (corner, move mode, size, opacity; tray and quick settings switch).
- **"Now gaming" status:** detects Steam and known games, with controller icon, Steam picture and play time; **Join game** for Steam games that support `+connect`.
- **Quick settings** (gear button) with a collapsible **Beta** group.
- **Settings search** with a sticky sidebar, and **accessibility switches**.
- **Person menu** (right-click) with icons and **Join channel**, which moves you into that person's channel (also for friends in the Friends list).
- **Full profile** with a private note about the person; **friends** (added from the card, menu or profile, identified by certificate so renames do not matter) in a collapsible right-hand "Friends" section showing online state and where they are.
- **Member column:** collapsible "In <channel>" and "In other channels" sections, and a "Server overview" label above the channel tree. Open/closed state is remembered.
- **History sync** between Mumcord clients (channel messages only, marked "from X's history"; on by default, switchable in the wizard and settings). Another person's Mumcord shares at most its last 7 days; since 0.11.0 **Load earlier messages** pages further back and a history bot on the server can share older history.
- **Full-size images** on demand: thumbnails in chat, the original loads when you open it. (Beta; sending and receiving can be switched off separately in Settings, Chat.)
- **Positional audio** (Beta, off by default): voices of people sharing game positions are placed in 3D around you, via Mumble Link and the official **game plugins**. People currently sending positions show a small "3D" icon. Since 0.11.0 a viewer shows where they are around you, and hotkeys switch positional audio on or off and open the viewer.
- **24 EU languages**, picked in their own names; defaults to your OS language (13 more followed up to 0.12.0, for 37 in total: see [Look, languages and accessibility](#look-languages-and-accessibility)).
- **Privacy step** in the first-start wizard: a short summary of every network connection, with a link to the privacy statement.
- **Mumcord badge**, double-click for a private chat, several images by drop or paste, @mention chips, a pinned person card and design polish.
- **Beta:** positional audio, game plugins and full-size images are marked "Beta" because results depend on the game.
- **Coming later:** Windows in-game overlay (Epic 2). There is no overlay of any kind on macOS.

![Avatar stack in a crowded channel](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/channel-avatar-stack.png)
![Follow eye with unread badge](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/follow-unread-badge.png)
![Compact chat](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/chat-compact.png)

### Big servers

Tested with 1000 people in 305 channels:

- **Search** channels and people with **Ctrl+K**.
- **Jump to my channel** scrolls the list to where you are.
- Servers with more than about 50 channels start collapsed. Deep channel names stay readable.
- Avatars load only for rows near the screen. Measured on a stress test (1000 people, 305 channels, fast machine): 60 fps under heavy movement and talking, about 4 ms of UI work when one person moves, no freeze after connecting (previously about 13 s), and 2 avatar requests on connect instead of 98-307. A slow-laptop profile reaches 34-41 fps; there the first render of the whole tree can still take a good fraction of a second.

## Voice and audio

- Voice activation (default), push-to-talk or, since 0.10.0, **Always on** (sends all the time, like Mumble's "Continuous"; muting or deafening still stops sending).
- Noise suppression in four levels (Light, Standard, Advanced AI, Off), echo cancellation and automatic input gain; each can be switched off in settings.
- Device selection without reconnecting, live level meter and a microphone test that plays your own voice back.
- Automatic audio quality: the highest bitrate the server allows, lowered when packet loss rises and raised again when it recovers. Adaptive jitter buffer for low delay on stable connections.
- Encrypted UDP voice with automatic fallback to TCP tunnelling.
- Self mute and self deafen (deafen implies mute); others see these states.
- **Music quality switch** (v0.1.1) allows higher bitrates for sharing music.
- **Manual voice activation threshold** instead of the automatic one.
- **"Now playing" status:** share what you are listening to (Linux and Windows; not macOS).
- **Real-time audio scheduling (0.4.4):** capture and playback threads ask for real-time priority (rtkit on Linux, MMCSS on Windows, a time-constraint policy on macOS), so voice crackles less under heavy CPU load. A buffer under- or overrun no longer restarts the audio stream. Connection info shows dropouts, late frames, concealed frames, jitter-buffer delay, processing time and whether real-time audio is on.
- Audio per channel (Voice, Music and Jam presets), low-latency mode and a voice quality quick panel: [Channel audio profiles](Channel-Audio-Profiles).
- Whisper and shout: [Hotkeys and whisper](Hotkeys-and-Whisper).
- Listen to other channels without joining them (0.11.0): [Listening to channels](Listening-to-Channels).
- Record the call you are in (0.11.0): [Call recording](Call-Recording).
- **Also remove other apps' sound** (Beta, Linux with PipeWire since 0.11.0, Windows and macOS since 0.12.0): keeps music, videos and games from your speakers out of your microphone. See [Other apps' sound in your microphone](Other-Apps-Sound-in-Microphone).
- **Lower other apps while people talk** (0.12.0, Linux and Windows): see [Lowering other apps](Lowering-Other-Apps).
- Short sounds (someone joins/leaves your channel, mute/deafen, new message in a followed channel or private chat, a join sound when you enter a channel, a channel-switch sound, a hang-up sound when you disconnect, a goodbye sound when you quit while in voice), toggled per event in Settings > Voice & Audio > Sounds. Since 0.11.0 messages and events can also be [read aloud](Read-Aloud).

#### Sounds

Since 0.6.0 there are two **sound themes**: **Classic**, short synthesized tones, and **Rich**, fuller sounds. Pick one under **Sound theme** in Settings > Voice & Audio > Sounds and listen with the preview button. From 0.6.1 new profiles start with Classic. Since 0.14.0 you can also import sound packs (Retro Arcade and Calm come built in) or replace single sounds with your own files; see [Creating sound packs](Creating-Sound-Packs).

### Push-to-talk

- Works while another app is focused. Keys and mouse buttons (such as side buttons) are supported.
- Windows, macOS and X11: native support. On macOS the system asks for the Accessibility permission.
- **Linux Wayland:**
  - Keyboard push-to-talk uses the desktop's global-shortcuts portal. On KDE a portal dialog appears to confirm the shortcut.
  - Portals cannot capture mouse buttons. The setting "Allow mouse buttons (requires input group)" reads mouse devices directly. It is off by default and needs membership of the `input` group.
  - If your desktop offers no global-shortcuts portal, keyboard push-to-talk is shown as unavailable and voice activation is suggested.
  - The switch **"Compatibility mode (X11)"** runs Mumcord through the desktop's X11 compatibility layer, so push-to-talk works without a desktop dialog and without the `input` group. It is less isolated than the modern way, and takes effect after a restart.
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

- Tray icon showing connection and talk state, with every connected server, Mute, Deafen, Do Not Disturb, a voice-server switcher, Show and Quit.
- Closing the window while connected asks once whether to minimize to tray or quit, with "Remember my choice".
- **Message notifications** for new messages in channels you receive (your own and followed channels) and in private chats, except the chat on screen. In Settings, Sounds & notifications choose **In-app** (a toast at the bottom right while Mumcord is in front), **Desktop** (a system notification), **Both** or **Off**. Clicking a notification opens that chat. Bursts are grouped per channel. Message content is never written to logs.
- **Start at login:** the first-start wizard asks, and Settings has the same switch (off by default) plus **Start minimized** (on by default), which goes straight to the tray.
- **Since 0.5.0:** a [notification centre](Notifications-and-Do-Not-Disturb) (bell in the chat header), Do Not Disturb, a full tray menu and [global hotkeys](Hotkeys-and-Whisper).

![Notification toast](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/notification-toast.png)

## Look, languages and accessibility

- Themes follow the system setting; dark is the default design and light is fully supported, with a manual override.
- Design refreshed after mumcord.app: indigo, cream and violet, gradient only on highlights.
- Languages: 37, all 24 official EU languages, Simplified Chinese (简体中文, since 0.10.0), Hindi (हिन्दी) and Klingon (tlhIngan Hol, only when you pick it; both since 0.10.1), and since 0.12.0 Bosnian (Bosanski), Icelandic (Íslenska), Japanese (日本語), Korean (한국어), Norwegian Bokmål (Norsk bokmål), Serbian (Српски, in the Cyrillic script), Traditional Chinese for Hong Kong (繁體中文（香港）), Traditional Chinese for Taiwan (繁體中文（台灣）), Turkish (Türkçe) and Ukrainian (Українська), shown in their own names in the picker and the tray menu. Defaults to your OS language and switches without a restart. Corrections are welcome via issues.
- Accessibility target is WCAG 2.2 AA: keyboard operation, screen-reader labels, system theme and scaling respected.

## Diagnostics and privacy

- "Save diagnostic file" writes app version, OS, audio devices, connection statistics and recent log lines. It contains no chat contents, passwords, certificates or personal data.
- **Clear cache (0.4.4):** Settings, Privacy shows the size of the link preview and image cache, the web engine cache and temporary files, with a Clear cache button and per-category checkboxes. Chat history, settings, servers, certificates, friends and notes are never touched.
- **History sync respects deletion (0.4.4):** history you cleared does not come back from other users' copies.
- No telemetry and no automatic crash reports.

## Watch party and screen sharing

See [Watch party and screen sharing](Watch-Party-and-Screen-Share) and, for cameras, [Cameras](Cameras). Start them from the **Apps** menu in the message composer.

## Platforms

Linux (X11 and Wayland; KDE and GNOME tested), Windows 10/11, macOS (current and previous major version). macOS builds are signed and notarized since 0.4.1; Windows builds are code-signed from 0.6.1 on (see [Privacy and code signing](Privacy-and-Code-Signing)): AppImage, Windows installer, a portable Windows zip and, since 0.8.0, two DMGs (one for Apple Silicon, one for Intel). FreeBSD 15.x (amd64) is supported since 0.8.0 with a `.pkg`. Mumcord can [update itself](Updates) (not on FreeBSD, where `pkg upgrade` does it). See [Installation](Installation).

## Status and what comes next

Full details on the [Roadmap](Roadmap) page.

- **Epic 2** (multi-server, themes, watch party, screen sharing) shipped in 0.4.0 to 0.4.4. See [Epic 2](Epic-2-Multi-Server-and-Themes).
- **Epic 3** (comfort and polish) shipped in 0.5.0. See [Epic 3: Comfort and polish](Epic-3-Comfort-and-Polish).
- **Epic 3.1** (plugin system) shipped in 0.6.0. See [Plugins](Plugins).
- **Epic 4.1** (camera sharing) and the plugin platform 1.1 shipped in 0.7.0. See [Cameras](Cameras) and [Plugins](Plugins).
- **Epic 4** (admin features) shipped in 0.7.0 to 0.8.0. See [Server administration](Server-Administration).
- **Later (Epics 5, 6 and Epic future):** see the table below.

| Status | When | What |
|---|---|---|
| Built | Stage 1a (v0.1.0 alpha), music quality switch (v0.1.1), stage 1b chat features (v0.2.0), stages 1c and 1d (v0.3.0) | Everything described above |
| Built | Epic 2 (0.4.0 to 0.4.4) | Multi-server, shareable themes, watch party and screen sharing: see [Epic 2](Epic-2-Multi-Server-and-Themes) |
| Built | Epic 3 (0.5.0) | Comfort and polish: see [Epic 3](Epic-3-Comfort-and-Polish) |
| Built | Epic 3.1 (0.6.0, fixes in 0.6.1) | Plugin system and the official plugins: see [Plugins](Plugins) |
| Built | Epic 4.1 and plugin platform 1.1 (0.7.0) | Cameras, screen sharing upgrade, plugin API 1.1 and the plugin security score: see [Cameras](Cameras) and [Plugins](Plugins) |
| Built | Epic 4 (0.7.0 to 0.8.0) | Admin features: permission-aware admin actions, channel management, permissions and groups, kick and ban with ban list, registered users, admin chat commands, server-side mute/deafen: see [Server administration](Server-Administration) ([overview #247](https://github.com/Mumcord/mumcord/issues/247)) |
| Built | 0.11.0 | Read aloud, call recording, listening to other channels, positional audio viewer, history sync with search, editing and deleting messages, Mumble plugins, server actions and remote control: see [New in 0.11.0](#new-in-0110) |
| Built | 0.12.0 | Lowering other apps while people talk, other apps' sound out of the microphone on Windows and macOS, emoji picker and reactions, ten new languages, Mumble plugin key presses: see [New in 0.12.0](#new-in-0120) |
| Built | Epic 5 | Mumcord Mobile 0.1.0: Android on Google Play and as an APK, iPhone through TestFlight (App Store in review): see [Installation](Installation#phone-app-mumcord-mobile) ([overview #228](https://github.com/Mumcord/mumcord/issues/228)) |
| Later | Epic 6 | Release and distribution (signed macOS and Windows builds are done): opt-in crash reports, store/package listings and app store publishing (Flathub [#178](https://github.com/Mumcord/mumcord/issues/178), app stores [#245](https://github.com/Mumcord/mumcord/issues/245)) |
| Later | Epic future | GIF search and other later ideas |

The roadmap is a proposal in `specs/01-foundation-specification.md` (section 14) and may change. A web version is not planned. Nothing server-side will ever be required.
