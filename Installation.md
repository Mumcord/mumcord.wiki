# Installation

Mumcord is in early development. macOS builds are signed and notarized since 0.4.1; Windows builds are code-signed from 0.6.1 on. See [Privacy and code signing](Privacy-and-Code-Signing).

## Download a release

Releases are built from version tags (see Releasing in [Development](Development#releasing)). Each release is first created as a draft and becomes public when the maintainer publishes it. Open the **Releases** page: <https://github.com/Mumcord/mumcord/releases>. The newest release is always at <https://github.com/Mumcord/mumcord/releases/latest>. 0.6.0 brought [plugins](Plugins); 0.6.1 fixes them on macOS and is the first release with a signed Windows installer. 0.8.0 adds FreeBSD 15.x (amd64) as a platform and splits the macOS download into one file for Apple Silicon and one for Intel. 0.10.0 adds a signed [package repository](Package-Repository) for Linux and FreeBSD. From 0.11.0 on, Mumcord needs SSE4.2 on Intel and AMD processors (Intel Core i from 2008 on, AMD from Bulldozer, 2011, on); Intel Core 2, AMD Phenom II and Athlon II are no longer supported. ARM64 and Apple Silicon are not affected. Mumcord is licensed under AGPL-3.0; versions up to 0.1.1 were MIT.

| System | File |
|---|---|
| Linux and FreeBSD repository | [packages.mumcord.app](Package-Repository) for APT, DNF, zypper, pacman and FreeBSD `pkg`; updates come with your system's updates |
| Linux | `*.deb`, `*.rpm`, `*.AppImage` (x86_64 and ARM64), AUR `mumcord-bin` |
| Windows | `*.exe` (installer), `Mumcord_<version>_x64-portable.zip` (portable); code-signed from 0.6.1 on |
| macOS (Apple Silicon) | `Mumcord_<version>_aarch64.dmg` (M1 and newer) |
| macOS (Intel) | `Mumcord_<version>_x64.dmg` |
| FreeBSD 15.x (amd64) | `mumcord-<version>.pkg`, see [FreeBSD](#freebsd) |
| Homebrew (macOS, Linux) | `brew install --cask mumcord/tap/mumcord` (macOS), `brew install mumcord/tap/mumcord` (Linux), see [Homebrew](#homebrew) |

Each release also has a `SHA256SUMS` file and, per package type, a software bill of materials (`mumcord-<version>-<platform>.cdx.json`, CycloneDX format). To verify a download, run `sha256sum -c SHA256SUMS --ignore-missing` (Linux), or compare the hash of the file with the matching line. Every build is installed on a fresh machine and smoke-tested against a local Mumble server before the draft is created. Since 0.8.0 each release also carries its signed build provenance as `mumcord-<version>.intoto.jsonl`, so you can check a download offline with `gh attestation verify <file> --repo Mumcord/mumcord --bundle mumcord-<version>.intoto.jsonl`.

### Release candidates

Coming versions can be tried early as pre-releases on the Releases page (for example "Mumcord 0.8.0 RC 1"), with every package. A release candidate never becomes the newest release, so the link above, the one-line installer, Homebrew and the AUR keep giving you final releases only. The final release installs over a release candidate. To get release candidates through the in-app updater, see [Updates](Updates#update-channel).

### Updates

From 0.5.0 Mumcord checks for updates itself and can install them (AppImage, Windows installer and macOS app). On FreeBSD the app never updates itself: use `pkg upgrade`. Installed from the [package repository](Package-Repository), Mumcord updates with your package manager, and the update dialog shows the command. See [Updates](Updates).

### Test builds from branches

The "Test builds" workflow no longer runs on branch pushes. If there is no published release yet, ask the maintainer for a build.

## Unsigned app warnings

These apply only to older builds that are not signed: Windows builds up to 0.6.0 and macOS builds before 0.4.1. Windows builds from 0.6.1 on are signed with a Certum certificate and show the publisher instead of "unknown publisher".

- **Windows (0.6.0 and older):** SmartScreen warns about an unknown publisher. Choose "More info", then "Run anyway". A new signed release can still show a SmartScreen notice for a short time until it has built up reputation; the same steps apply.
- **macOS:** only for builds older than 0.4.1. Gatekeeper blocks the app on first launch; open it via right-click, "Open" in Finder, or allow it under System Settings, Privacy & Security. From 0.4.1 on there is no warning.
- **Linux:** no warning. Make the AppImage executable first.

Mumcord updates itself from 0.5.0 on; see [Updates](Updates).

## Linux

### Package repository (recommended)

On Debian, Ubuntu, Linux Mint, Fedora, openSUSE and Arch, the easiest way to stay up to date is Mumcord's signed package repository: add it once and Mumcord updates with `apt upgrade`, `dnf upgrade`, `zypper update` or `pacman -Syu`. The one-line installer below sets it up for you; the manual steps and the key fingerprint are on [Package repository](Package-Repository).

### One-line installer

    curl -fsSL https://github.com/Mumcord/mumcord/releases/latest/download/install.sh | sh

Since 0.10.0 it asks how to install Mumcord: from the [package repository](Package-Repository) (the default where your distribution supports it), as a downloaded package (`.deb`, `.rpm`, or the AUR package `mumcord-bin` on Arch when `paru` or `yay` is installed and the AUR has it), or as the AppImage. On other distributions it installs the AppImage. To choose without being asked, add `-s -- --method repo` (or `package`, `appimage`) after `sh`; the environment variable `MUMCORD_INSTALL_METHOD` does the same. Whenever the AppImage is installed, it checks for H.264 video support (see below). Since 0.4.3 the installer has a new look (a Mumcord banner, numbered steps with a download spinner, success and warning marks and a summary at the end; plain text in logs, pipes, with `NO_COLOR` or `TERM=dumb`). It no longer asks about gst-libav when it is already installed, and when it is missing it asks whether to install it right away. To remove Mumcord, add `-s -- --uninstall` after `sh`; since 0.10.0 this also removes the package repository setup. Settings and your certificate stay.

### AppImage

    chmod +x Mumcord_*.AppImage
    ./Mumcord_*.AppImage

If FUSE is not available, run it with `APPIMAGE_EXTRACT_AND_RUN=1 ./Mumcord_*.AppImage`.

Requirements:

- A WebKitGTK 4.1 runtime (`libwebkit2gtk-4.1`) and the AppIndicator library (`libayatana-appindicator3`) for the tray icon.
- A **Secret Service** provider for the identity and server passwords, such as GNOME Keyring or KWallet (with its Secret Service interface enabled). It must be unlocked.
- ALSA/PulseAudio/PipeWire audio.
- For global push-to-talk on Wayland, see [Troubleshooting](Troubleshooting).

### GStreamer and H.264 (watch party)

Watch party video uses the GStreamer plugins on your system. The `.deb`, `.rpm` and AUR packages depend on them. The AppImage bundles the plugins it needs (about 190 MB) and plays YouTube via VP9, but does not bundle H.264 (gst-libav). Since 0.4.2 it also ships the Opus audio parser YouTube needs. Videos that YouTube only serves as H.264 may not play until you install gst-libav; the AppImage also loads system plugins, and the player shows a hint when a codec is missing:

- Debian, Ubuntu: `sudo apt install gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-libav`
- Fedora: `sudo dnf install gstreamer1-plugins-good gstreamer1-plugins-bad-free gstreamer1-libav` (`gstreamer1-libav` may need RPM Fusion)
- Arch, CachyOS, Manjaro: `sudo pacman -S gst-plugins-good gst-plugins-bad gst-libav`
- openSUSE: `sudo zypper install gstreamer-plugins-good gstreamer-plugins-bad gstreamer-plugins-libav`

Logs are in `~/.local/share/app.mumcord.client/logs/` (see [Troubleshooting](Troubleshooting#logs)).

## Homebrew

The tap [Mumcord/homebrew-tap](https://github.com/Mumcord/homebrew-tap) installs the latest release and follows new releases by itself (a scheduled check there updates the version and checksums from the release's `SHA256SUMS`).

**macOS:**

```sh
brew install --cask mumcord/tap/mumcord
```

This installs the same signed and notarized app as the `.dmg`. Mumcord updates itself, so `brew upgrade` leaves it alone unless you add `--greedy`. `brew uninstall --cask --zap mumcord` also removes settings, logs and caches.

**Linux** (x86_64 and ARM64):

```sh
brew install mumcord/tap/mumcord
```

This installs the AppImage as `mumcord`. Homebrew cannot install system packages, so two things come from your distribution (`brew info mumcord/tap/mumcord` lists them):

- **FUSE 2** to start the AppImage (Debian/Ubuntu `libfuse2`, Ubuntu 24.04+ `libfuse2t64`, Fedora `fuse-libs`, Arch `fuse2`). Without it, start it with `mumcord --appimage-extract-and-run`.
- **gst-libav** for H.264 videos (see [GStreamer and H.264](#gstreamer-and-h264-watch-party)). Homebrew's own GStreamer does not help: the AppImage brings its own GStreamer, which only loads plugins built for its version.

For a regular system install with everything included, use the `.deb` or `.rpm` instead.

## Windows

The portable zip runs without installing: unpack it and start `Mumcord.exe`. Its `portable` file keeps data, settings and logs in a `MumcordData` folder beside it, and it registers no `mumble://` handler and no start at login.

Run the `*-setup.exe`. It needs the WebView2 runtime (preinstalled on Windows 11).

## macOS

Since 0.8.0 there are two downloads: `Mumcord_<version>_aarch64.dmg` for Apple Silicon (M1 and newer) and `Mumcord_<version>_x64.dmg` for Intel. Each is built natively, signed, notarized and smoke-tested on its own architecture, and the download and the installed app are about half the size of the former universal app. Open the `.dmg` for your Mac and drag Mumcord into Applications. Push-to-talk with a mouse button asks for the Accessibility permission. An installed universal app (0.7.x and older) updates to the build for its own Mac.

- **Local Network:** macOS asks whether Mumcord may find devices on your local network. Allow it, otherwise local servers and direct connections (screen sharing, full-size images) cannot work. You can change it later under System Settings, Privacy & Security, Local Network.
- **Keychain and microphone:** the keychain asks once per session for each saved secret (identity, server passwords); choose "Always Allow" to stop the prompts. The microphone permission is asked once, when the microphone is first used, not when you only list devices in the setup wizard or settings.
- **Screen sharing** needs the "Screen & System Audio Recording" permission; the microphone asks for its own permission.
- **Logs:** `~/Library/Logs/app.mumcord.client/`. If a connection fails, the app and the log give the reason (for example "No route to host" points to the Local Network setting).
- **Signing:** macOS builds from 0.4.1 on are signed and notarized, so Gatekeeper no longer warns (see [Privacy and code signing](Privacy-and-Code-Signing)).
- **Plugins:** Mumcord 0.6.0 on macOS closes as soon as a plugin starts. Update to 0.6.1 or newer.

## FreeBSD

Since 0.8.0 Mumcord runs on FreeBSD 15.x (amd64). Since 0.10.0 the easiest way is the [package repository](Package-Repository): set it up with the one-line installer below (it is the default choice there) or by hand, then `pkg install mumcord` and `pkg upgrade` work like for any other package.

Or download `mumcord-<version>.pkg` from the Releases page and install it:

    sudo pkg add ./mumcord-<version>.pkg

The package brings what it needs, including the media decoders for video. Remove it with `pkg delete mumcord`. Since 0.9.0 there is also a one-line installer for FreeBSD. Since 0.10.0 it asks whether to set up the package repository (the default) or to download the release's `.pkg`, check it against `SHA256SUMS` and install it; it installs the packages Mumcord needs, and with the downloaded `.pkg` you update by running it again (`-s -- --method repo` or `package` chooses without asking):

    fetch -qo - https://github.com/Mumcord/mumcord/releases/latest/download/install.sh | sh

The Linux one-liner with `curl` is for Linux only.

- **Updates:** come with `pkg upgrade`. The app never updates itself there.
- **What works:** voice, chat, file sharing, watch party, Wasm plugins, hotkeys and push-to-talk, tray and notifications, positional audio, and screen sharing of the whole X11 screen. Direct Mumcord-to-Mumcord connections work as on Linux. Opening a `mumble://` link hands it to the window that is already running.
- **Not available:** camera and AI backgrounds, the in-game overlay, screen-share sound and the window picker. Settings, About says so. Protected (DRM) video opens in the browser, and a missing media decoder is named with the `pkg install` line that fixes it.
- **Intel graphics** need the `drm-66-kmod` driver, and **real-time audio** needs the `realtime` group. `pkg info -D mumcord` repeats both.

See also [Building](Building#freebsd).

## Raspberry Pi 4

Mumcord runs on a Raspberry Pi 4 with 64-bit Raspberry Pi OS (`uname -m` says `aarch64`), using the normal Linux ARM64 packages or the package repository.

- **Display:** since 0.10.0 the window no longer shows as corrupted horizontal stripes with WebKitGTK 2.54. Mumcord turns off WebKit's DMA-BUF renderer on that board only; a `WEBKIT_DISABLE_DMABUF_RENDERER` you set yourself is never overwritten.
- **Push-to-talk:** the stock labwc desktop offers no global-shortcuts portal, so keyboard push-to-talk is shown as unavailable. Use voice activation, Always on, or the compatibility mode (X11).
- **Identity:** the first identity needs an unlocked default keyring. An auto-login desktop may have a keyring service running but no default keyring: create and unlock a password-protected one with the desktop's keyring manager.

Building and testing on the Pi: [docs/raspberry-pi.md](https://github.com/Mumcord/mumcord/blob/main/docs/raspberry-pi.md).

## Phone app (Mumcord Mobile)

Mumcord Mobile 0.1.0 is the Mumcord app for phones. It is a separate app from the desktop client.

- **Android:** [Google Play](https://play.google.com/store/apps/details?id=app.mumcord.mobile), or the APK from the [latest release](https://github.com/Mumcord/mumcord-mobile/releases/latest).
- **iPhone:** join through [TestFlight](https://testflight.apple.com/join/nXS15tyr). The App Store version is in review.
- More at [mumcord.app/mobile](https://mumcord.app/mobile).

To move your identity and server list from the desktop app, use **Send to your phone…** in Settings > Account & Identity (see [Settings and setup wizard](Settings-and-Setup-Wizard)). Updates for the phone app come through Google Play or TestFlight; with the APK, install the next one from the releases page.

## Camera permission (0.7.0)

Cameras ([Cameras](Cameras)) need your system's permission to use the camera:

- **Windows:** if you see "Windows blocks camera access for desktop apps", press **Open camera settings** and allow desktop apps to use the camera.
- **macOS:** if you see "macOS blocks camera access for Mumcord", press **Open Privacy settings** and allow Mumcord under Camera.
- **Linux:** Mumcord asks through the desktop's camera permission dialog (xdg-desktop-portal, with PipeWire). If you see "Camera access was denied", allow it and press **Try again**.
- If Mumcord says "No camera found", connect a camera; it appears in the list by itself. If background effects are unavailable on your PC, the preview says why and you can use background None.

More in [Troubleshooting](Troubleshooting#camera).

## Which server can I use?

Any standard Mumble server, 1.4 or newer for all features. Do not test against servers you do not own; use a local one (see [Development](Development)).
