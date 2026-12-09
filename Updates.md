# Updates

Since 0.5.0 Mumcord can update itself. It never restarts on its own: you decide when.

![Update available dialog](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/updater-available-dark.png)

This page is about the desktop app. Mumcord Mobile updates through Google Play or TestFlight (see [Installation](Installation#phone-app-mumcord-mobile)).

## How it works

- Mumcord checks for a new version when it starts and then every 12 hours (you can change the interval).
- If there is one, the **Update available** dialog lists the changes of every version since yours. Choose **Download and install**, **Skip this version** or **Remind me later**.
- The download shows progress, size and time left. You can cancel it and keep using Mumcord meanwhile.
- Each update is checked against Mumcord's updater signature and the release's `SHA256SUMS` before it is installed. A file that fails the check is discarded with a clear error.
- When the update is ready, **Restart to update** appears in the dialog, as a toast and in the [notification centre](Notifications-and-Do-Not-Disturb). Mumcord then restarts, reconnects and rejoins your channels.

![Download progress](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/updater-downloading-dark.png)
![Update ready](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/updater-ready-dark.png)

## Settings

**Settings > Updates** (and the setup wizard) offers:

- **Download automatically**: downloads in the background, still asks before restarting.
- **Notify only**: tells you, downloads nothing.
- **Off**: Mumcord contacts nothing.

You can also set the check interval, see the last check with **Check now**, and stop skipping a version. Since 0.8.0 there is also an **Update channel**, see below.

![Updates settings](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/updater-settings-dark.png)

## Update channel

Since 0.8.0 **Settings > Updates** has an **Update channel**:

- **Stable** (default): final releases only.
- **Release candidates**: early builds of the next version, published as pre-releases (for example "Mumcord 0.8.0 RC 1") on the Releases page.

With release candidates chosen, the update notice and the "ready to restart" note show a **Release candidate** badge, and the notice warns that it is a pre-release build. A release candidate is offered the next release candidate and then the final release, and the final release installs over it. People on the Stable channel are never offered a release candidate. Homebrew, the AUR and the one-line installer only follow final releases.

## Which install types update themselves

| Install type | Behaviour |
|---|---|
| AppImage, Windows installer, macOS app | Updates itself |
| [Package repository](Package-Repository) (APT, DNF, zypper, pacman; 0.10.0) | Shows the package-manager command, for example `sudo apt update && sudo apt install --only-upgrade mumcord` |
| `.deb`, `.rpm`, AUR | Shows the package-manager command |
| Portable Windows zip, read-only AppImage | Links to the release page |
| FreeBSD `.pkg` or package repository | Never updates itself: use `pkg upgrade` |

For manual downloads see [Installation](Installation).
