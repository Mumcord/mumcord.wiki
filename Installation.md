# Installation

Mumcord is in early development. There are no signed releases yet; only **unsigned test builds**.

## Get a test build

Test builds are produced by the "Test builds" GitHub Actions workflow (`.github/workflows/release.yml`). It runs on pushes to the `epic-1` branch and can be started by hand ("Run workflow"). Nothing is published as a GitHub release.

1. Open the repository's **Actions** tab: <https://github.com/ToBee94/mumcord/actions>
2. Pick the latest successful "Test builds" run.
3. Download the artifact for your system from the run page (you need to be logged in to GitHub):

| System | Artifact name | Contents |
|---|---|---|
| Linux | `mumcord-linux-unsigned-test-build` | `*.AppImage` |
| Windows | `mumcord-windows-unsigned-test-build` | `*-setup.exe` (NSIS installer) |
| macOS | `mumcord-macos-unsigned-test-build` | `*.dmg` |

Each artifact also contains `UNSIGNED-TEST-BUILD.txt` with the commit and the workflow run. Artifacts are kept for 14 days. Each build is installed on a fresh runner and smoke-tested against a local Mumble server before you get it.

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

Open the `.dmg` and drag Mumcord into Applications. Push-to-talk with a mouse button asks for the Accessibility permission.

## Which server can I use?

Any standard Mumble server, 1.4 or newer for all features. Do not test against servers you do not own; use a local one (see [Development](Development)).
