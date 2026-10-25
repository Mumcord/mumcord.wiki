# Installation

Mumcord is in early development. Builds are **unsigned** until code signing is set up. See [Privacy and code signing](Privacy-and-Code-Signing).

## Download a release

Releases are built from version tags (see Releasing in [Development](Development#releasing)). Each release is first created as a draft and becomes public when the maintainer publishes it. Open the **Releases** page: <https://github.com/ToBee94/mumcord/releases>. **v0.3.1 is the current release**, a hotfix for v0.3.0 (stages 1c and 1d: in-game and people): Music quality packets fit Mumble's limit and chat links open again on Linux. It is licensed under AGPL-3.0; earlier versions (v0.1.0, the first unsigned alpha, and v0.1.1) were MIT.

| System | File |
|---|---|
| Linux | `*.AppImage` |
| Windows | `*.exe` (installer) |
| macOS | `*.dmg`, universal (Apple Silicon and Intel) |

Each release also has a `SHA256SUMS` file. To verify a download, run `sha256sum -c SHA256SUMS --ignore-missing` (Linux), or compare the hash of the file with the matching line. Every build is installed on a fresh machine and smoke-tested against a local Mumble server before the draft is created.

### Test builds from branches

The "Test builds" workflow no longer runs on branch pushes. If there is no published release yet, ask the maintainer for a build.

## Unsigned app warnings

- **Windows:** SmartScreen warns about an unknown publisher. Choose "More info", then "Run anyway".
- **macOS:** Gatekeeper blocks the app on first launch. Open it via right-click, "Open" in Finder, or allow it under System Settings, Privacy & Security.
- **Linux:** no warning. Make the AppImage executable first.

Signed installers and auto-update are planned (Epic 5).

## Linux

    chmod +x Mumcord_*.AppImage
    ./Mumcord_*.AppImage

If FUSE is not available, run it with `APPIMAGE_EXTRACT_AND_RUN=1 ./Mumcord_*.AppImage`.

Requirements:

- A WebKitGTK 4.1 runtime (`libwebkit2gtk-4.1`) and the AppIndicator library (`libayatana-appindicator3`) for the tray icon.
- A **Secret Service** provider for the identity and server passwords, such as GNOME Keyring or KWallet (with its Secret Service interface enabled). It must be unlocked.
- ALSA/PulseAudio/PipeWire audio.
- For global push-to-talk on Wayland, see [Troubleshooting](Troubleshooting).

## Windows

Run the `*-setup.exe`. It needs the WebView2 runtime (preinstalled on Windows 11).

## macOS

Open the universal `.dmg` (one file for Apple Silicon and Intel) and drag Mumcord into Applications. Push-to-talk with a mouse button asks for the Accessibility permission.

## Which server can I use?

Any standard Mumble server, 1.4 or newer for all features. Do not test against servers you do not own; use a local one (see [Development](Development)).
