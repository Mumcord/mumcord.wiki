# Troubleshooting

## Push-to-talk on Linux Wayland

Wayland does not let apps read keys globally. Mumcord uses the desktop's global-shortcuts portal for keyboard push-to-talk.

- **KDE shows a dialog:** this is the portal asking you to confirm the shortcut. Accept it. Mumcord registers itself with the portal before binding shortcuts. Make sure you installed the app in a way that provides its desktop entry (the AppImage and packages do).
- **"Push to talk isn't available":** your desktop offers no global-shortcuts portal. Voice activation and Always on work without a key. Alternatively, use Compatibility mode (below).
- **Mouse buttons do not work:** the portal cannot capture mouse buttons. Turn on Settings, Voice, "Allow mouse buttons (requires input group)", then add yourself to the `input` group and log out and in again:

      sudo usermod -aG input $USER

  Mumcord shows this exact command when permission is missing. Be aware that `input` group membership lets any program you run read all input devices, including the keyboard. That is why the option is off by default. Mumcord opens only mouse devices and reacts only to the one configured button; it never logs input.
- **Compatibility mode (X11):** the switch under Settings, Voice runs Mumcord through the desktop's X11 compatibility layer (XWayland). Push-to-talk then works without a portal dialog and without the `input` group. It takes effect after a restart (Mumcord offers "Restart now" and disconnects briefly). It is less isolated than the modern way.
  - On KDE, your desktop decides what Mumcord may see under **System Settings, Legacy X11 App Support**. By default only key combinations and modifier keys work; mouse buttons only if you allow them there.

On X11, Windows and macOS push-to-talk works natively. On macOS, allow Mumcord under System Settings, Privacy & Security, Accessibility when asked.

## Overlay on KDE Wayland

Clicks already pass through the window overlay, but KDE on Wayland does not let an app keep its own window on top or place it, so the overlay may sit behind games or windows.

- Open Settings, Overlay and use the helper button to create the **KWin window rule** in one click.
- Prefer to set it up yourself? Use "Open KDE window rules" and add a rule for the Mumcord overlay window.
- Alternative: switch on **Compatibility mode** (Settings, Voice; see above). Mumcord then runs through XWayland, where the overlay behaves normally. It takes effect after a restart.
- Games in exclusive fullscreen hide any window overlay. Use borderless windowed mode, or the in-game overlay once it is released.
- There is no overlay on macOS.

## Dropping images

Drop images onto the **message box** (the text input at the bottom of the chat), not onto the message list. A dropped image then appears in a preview tray above the input; you can drop or paste several, then send. If a drop does nothing, paste the image with Ctrl+V instead. Since 0.4.3 pasting works for screenshot tools such as Spectacle and for image files copied in the file manager (regular image files up to 25 MB).

## Ctrl+R does not reload the app

Mumcord is a desktop app, not a web page: Ctrl+R (and F5) do not reload it. To recover from a problem, quit Mumcord and start it again.

## Linux: app icon and desktop entry

Mumcord's app id is `app.mumcord.client`. On Wayland, desktops match the window to a desktop entry of that name to show the icon and for the shortcut portal. The AppImage installs a matching desktop entry and icon on first start (`~/.local/share/applications/app.mumcord.client.desktop`). If you see a generic icon or the KDE shortcut dialog does not show Mumcord, start the AppImage once, then log out and in again so the desktop re-reads its entries.

## Linux AppImage: tray icon missing or crash at start

The tray needs the `libayatana-appindicator3` library. Current AppImages bundle it, so Mumcord starts even if your system lacks it. Older AppImages crashed without it: update, or install `libayatana-appindicator3-1` (Debian/Ubuntu; `libayatana-appindicator` on Arch). On GNOME the tray icon also needs the AppIndicator extension, otherwise it stays invisible.

Since 0.11.0 the fallback tray icon (used when no system tray is running at start) speaks the StatusNotifierItem protocol instead of going through the deprecated AppIndicator library: it shows up as soon as a system tray starts, and the notice "libayatana-appindicator is deprecated" is gone.

## What the status icons mean

Hover an icon for its tooltip.

- **Guest / registered:** whether the person is registered on this server.
- **Self mute / self deafen:** they muted or deafened themselves.
- **Server mute:** an admin muted them.
- **Suppressed:** they may not speak in this channel.
- **Muted for you:** you muted them locally (their name is red). Others still hear them.

## Keyring or "secure storage" errors

Mumcord keeps your identity certificate and server passwords in the OS secure storage and refuses to fall back to plain files.

- Message "Mumcord can't reach your system's secure storage": unlock your keyring or password manager and try again.
- Linux: you need a Secret Service provider running and unlocked, such as GNOME Keyring or KWallet (with its Secret Service interface enabled). A keyring with an empty password may not create the default collection; create or unlock a normal `login` keyring.
- Minimal desktops and containers often have no D-Bus session or keyring. Start one (for example `gnome-keyring-daemon --unlock --components=secrets` inside `dbus-run-session`) before starting Mumcord.

## Certificate change warning

Mumcord remembers the certificate of each server you trusted. If it changes, the connection is blocked with a clear warning until you decide.

- A legitimate reason: the server was reinstalled or its certificate renewed. Check with the server's administrator, compare the fingerprint, then accept the new one.
- Otherwise do not continue; someone may be intercepting the connection.

## Unregistered users and avatars

Unregistered people (guests) get a guest icon. Mumble servers keep an avatar only for **registered** users. If you are not registered, the server forgets your avatar when you disconnect. Mumcord remembers your avatar per saved server and sends it again on every connect, so it should reappear. A hint in the avatar settings explains this when you are not registered. To keep it on the server, register from the user menu, "Register on this server" (back up your identity first). Servers also limit image size; Mumcord scales avatars to fit.

## Cannot join voice after connecting

This is by design (the setting "Connect muted until I join a channel" is on by default; switch it off to connect unmuted). A fresh connect is read-only: you land in the default channel, muted and deafened. Join a channel (double-click or "Join") and unmute. After joining, your last mute and deafen setting is restored. After an app restart, a prompt above the chat offers to rejoin your last voice channel.

## Following a channel does not work

Following needs a server 1.4 or newer, and the server must allow listening. Older servers hide the feature. The test server `limit` mimics a server that refuses it.

## Logs

Mumcord writes rotating log files (7 kept) with a configurable level. Logs contain no chat contents, passwords, certificates or audio. The folder is the Tauri app log directory for the identifier `app.mumcord.client`:

| OS | Location |
|---|---|
| Linux | `~/.local/share/app.mumcord.client/logs/` |
| Windows | `%LOCALAPPDATA%\app.mumcord.client\logs\` |
| macOS | `~/Library/Logs/app.mumcord.client/` |

The Windows path is the Tauri default for `app_log_dir` and was not checked. The app data folder (with `mumcord.sqlite3`) sits next to the logs on Linux and Windows.

For bug reports, use **Settings, Diagnostics, Save diagnostic file**. It contains app version, OS, audio devices, connection statistics and recent log lines, with no chat, passwords or certificates.

## Windows and macOS security warnings

Windows builds are signed from 0.6.1 on and macOS builds since 0.4.1. Older Windows builds show a SmartScreen warning; see [Installation](Installation#unsigned-app-warnings).

## Plugins

- **macOS: Mumcord 0.6.0 closes when a plugin starts.** Fixed in 0.6.1; update Mumcord.
- A plugin misbehaves: switch it off in Settings > Plugins > Installed, or use **Turn off all plugins** (also in the command palette, Ctrl+Shift+P).
- Mumcord does not start because of a plugin: start it with `--no-plugins`, then remove the plugin. More on the [Plugins](Plugins) page.

## Camera

Cameras are new in 0.7.0. See [Cameras](Cameras). There is no camera on FreeBSD.

- **"No camera found. Connect a camera and it appears here."** Plug the camera in; the list updates by itself. Check that no other app blocks it.
- **"Camera access was denied" / permission denied.** The system blocks Mumcord. Windows: "Windows blocks camera access for desktop apps" and the button **Open camera settings**. macOS: "macOS blocks camera access for Mumcord" and **Open Privacy settings**. Linux: allow the camera in the desktop's permission dialog and press **Try again**.
- **"Camera stopped: another app is using your camera."** Close the other app and turn the camera on again.
- **"Camera stopped: the camera was disconnected"** or **"…sends unreadable pictures".** Reconnect the camera or try another one.
- **Background effects are not available** ("Background effects are not available on this PC: <reason>"). Use background None. If an effect is too heavy, "Your PC is too busy for this background effect. Try None."
- **"This image can't be used."** Use a PNG, JPEG or WebP file up to 10 MB.
- **Camera button disabled or greyed out.** The tooltip says why: the server has no relay, the relay is too old or does not allow cameras, peer-to-peer needs the relay (Settings > Privacy & Connections), you have no client certificate, or you are not in a voice channel.
- **"The camera room is full (9 of 9 cameras)"**, **"this server's relay is full right now"** or **"too many attempts. Try again in a minute."** Wait and try again.

## Raspberry Pi 4

- **Window shows horizontal stripes:** fixed in 0.10.0 for Raspberry Pi OS with WebKitGTK 2.54. If you set `WEBKIT_DISABLE_DMABUF_RENDERER=0` yourself, remove it.
- **Push-to-talk unavailable on labwc** and **identity cannot be saved**: see [Installation](Installation#raspberry-pi-4).

## FreeBSD

- **Intel graphics** need the `drm-66-kmod` driver. `pkg info -D mumcord` repeats this.
- **Real-time audio is off:** it needs the `realtime` group (`pkg info -D mumcord`).
- **A video or sound in the watch party or in chat does not play:** Mumcord names the package that is missing, with its `pkg install` line; install it and restart Mumcord. Protected (DRM) video cannot play in the app and opens in the browser.
- **No camera, overlay, screen-share sound or window picker:** these are not available on FreeBSD. Settings, About says so. Screen sharing captures the whole X11 screen.
- **Updates:** Mumcord never updates itself there; use `pkg upgrade`. With the [package repository](Package-Repository) every new release arrives that way.

More in [Installation](Installation#freebsd).

## Disk space and cache

Settings, Privacy shows how much space the caches use. **Clear cache** removes the link preview and image cache, the temporary files and (at the next start) the web engine cache. Tick only the categories you want. Chat history, settings, servers, certificates, friends and notes are never deleted. Clearing the cache also helps when a GIF or preview looks wrong.

## Crackling or dropouts in voice

Open the connection info. It lists audio dropouts, late audio frames, concealed frames, the jitter-buffer delay, the processing time and whether real-time audio is on. Dropouts with real-time audio **off** usually mean the system did not grant real-time priority: on Linux make sure rtkit is installed and running (most desktops have it). Many late or concealed frames with a high jitter delay point to the network rather than the computer. To report an audio problem, use **Save diagnostic file** in Settings, which includes the same counters, and attach it to the issue. Since 0.8.0, when Advanced (AI) noise suppression needs too long per frame (for example on an older processor under high load), Mumcord switches to the Standard model by itself, tries your choice again after 30 seconds and says so in a notice at the bottom right. On FreeBSD, real-time audio needs the `realtime` group. A collapsible overview with an overall rating is planned ([#152](https://github.com/Mumcord/mumcord/issues/152)).

## Known issues

- Open bugs are listed in the [issue tracker](https://github.com/Mumcord/mumcord/issues?q=is%3Aissue+is%3Aopen+label%3Abug).
- Fixed: a crash of the real-time capture thread on Linux (SIGXCPU, [#139](https://github.com/Mumcord/mumcord/issues/139)). Pasting images ([#50](https://github.com/Mumcord/mumcord/issues/50)) and messages lost on disconnect ([#74](https://github.com/Mumcord/mumcord/issues/74)) are fixed in 0.4.3: the connection now sends what is queued first, for at most 2 seconds, and quitting waits for it.

## Connection banner

The "couldn't connect" banner hides by itself after 60 seconds (hovering over it or focusing it pauses the timer) or when you click the close button. It comes back only for a new failure, and the server icon keeps showing the failed connection.

## Debugging plugin data

For problems between Mumcord clients (a screen share or watch party a late joiner does not see, history sync that does not arrive) the hidden [Packet inspector](Packet-Inspector) shows what was sent and received. Check an export before you post it: it can contain names and chat text.

## Illegal instruction at start

From 0.11.0 on, Mumcord needs SSE4.2 (the x86-64-v2 level) on Intel and AMD processors: Intel Core i from 2008 on, AMD from Bulldozer (2011) on. On an Intel Core 2, AMD Phenom II or Athlon II, Mumcord stops at start with "Illegal instruction"; use 0.10.1 there. ARM64 and Apple Silicon are not affected.

## Read aloud is greyed out

[Read aloud](Read-Aloud) uses the system's speech service and one of its voices. On Linux and FreeBSD that is Speech Dispatcher, which Mumcord does not bring along, so the switch is disabled with the reason until it is installed. Install it, then choose **Check again** in the card; no restart is needed:

| System | Command |
|---|---|
| Debian, Ubuntu, Mint | `sudo apt install speech-dispatcher espeak-ng` |
| Fedora | `sudo dnf install speech-dispatcher speech-dispatcher-espeak-ng` |
| openSUSE | `sudo zypper install speech-dispatcher espeak-ng` |
| Arch | `sudo pacman -S speech-dispatcher espeak-ng` |
| FreeBSD | `pkg install speech-dispatcher espeak-ng` |

## Other apps' sound still in the microphone

**Also remove other apps' sound** (Beta) works on Linux with PipeWire, and since 0.12.0 on Windows 10 and 11 and on macOS 14.2 and newer; elsewhere the switch says why it is not available ("Needs PipeWire" without PipeWire, "Needs macOS 14.2 or newer" on older macOS). On macOS it also needs the permission to record system audio: if the line below the switch says macOS has not allowed it yet, click **Open System Settings** and allow it. It needs echo cancellation, does not work in low-latency mode, and only removes sound that plays on the same output device as Mumcord. The line below the switch says whether it is active. Expect "clearly quieter", not "always gone": loud music through small speakers distorts, and distortion cannot be subtracted completely.

See [Keeping other apps' sound out of your microphone](Other-Apps-Sound-in-Microphone).

## Other apps are not lowered while people talk

**Lower other apps while people talk** (Settings > Voice & Audio > Other applications) works on Linux with PipeWire or PulseAudio and on Windows. It is not available on macOS and FreeBSD. Apps in "exclusive mode" on Windows, and apps on Linux that use another sound system, cannot be lowered. If you changed an app's volume yourself while it was lowered, Mumcord leaves that app alone until the next time. Check also that the app is not in **Never lower these apps**. See [Lowering other apps](Lowering-Other-Apps).

## Voice lags while Steam or a big download runs

Since 0.12.0 Mumcord marks its voice as real-time traffic, like the official Mumble client, so your computer, Wi-Fi and router can send it ahead of large downloads (on Windows through the system's built-in quality-of-service service). This cannot help when the internet line itself is full at your provider. Then limit the download speed in Steam or the other app, or turn on QoS in your router (often called SQM or "gaming priority").

## Mumble plugins and game plugins

- **"Cannot be loaded":** the plugin needs a system library that is missing (often a Visual C++ runtime on Windows), is built for another processor, or macOS refuses it. If every plugin shows it, the helper program `mumcord-mumble-plugin-host` is missing: reinstall Mumcord.
- **"This plugin has no version for this computer":** the bundle has no library for your system and processor; ask the author or install the single library file.
- **"Changed since you approved it":** the file is no longer the one you approved. Check where the change came from, then confirm it again or remove the plugin.
- **A plugin causes trouble at start:** start Mumcord with `--no-mumble-plugins`.

More in [docs/mumble-plugins.md](https://github.com/Mumcord/mumcord/blob/main/docs/mumble-plugins.md#troubleshooting).

## Remote control commands fail

Check the exit code: 3 means Mumcord is not running as your user or **Allow remote control** is off, 4 means the command would open the microphone and **Allow remote commands to open the microphone** is off, 5 means you are not in voice, 6 means push-to-talk is not your talk mode. See [Remote control](Remote-Control).

## Reporting a problem

Open an issue at <https://github.com/Mumcord/mumcord/issues> with the app version (Settings, About; the diagnostic file has it too), your OS, desktop (and Wayland/X11 on Linux), server version, and the diagnostic file. Never post passwords or your identity file.

Release builds show their version, for example `0.6.1`. Builds from CI show `dev~<short commit>` and local builds `dev~YYYYMMDD` (plus `-dirty` with uncommitted changes); report that exact text. A dev build does not check for updates.
