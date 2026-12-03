# Remote control

Since 0.11.0 other programs on your computer can control the running Mumcord: a desktop shortcut, a button box ("Stream Deck" style) or a small script. Typical uses are a mute or push-to-talk key on Wayland desktops such as Sway or Hyprland, where apps cannot register global keys themselves, a button that shows whether you are muted, and "mute when the screen locks".

The full guide with ready-made examples for Sway, Hyprland, KDE, button boxes and screen locking is [docs/remote-control.md](https://github.com/Mumcord/mumcord/blob/main/docs/remote-control.md).

## Turning it on

The **Remote control** card in Settings > Voice & Audio, below Hotkeys:

- **Allow remote control** (off by default). While it is off, Mumcord does not listen for commands at all.
- **Allow remote commands to open the microphone** (off by default). Without it, commands can mute and deafen you but never make you audible: unmute, undeafen and push-to-talk are refused.
- A remote push-to-talk ends by itself after 2 minutes (adjustable from 30 seconds to 10 minutes) in case the release never arrives. The microphone shows a "Remote" marker while it is held, and a notice tells you when a remote command opened the microphone.

Only programs of your own user on the same computer can send commands, never over the network, and no command returns names of people, channels or servers, chat or other data.

## Commands

`mumcord rpc <command>` with `mute`, `unmute`, `togglemute`, `deaf`, `undeaf`, `toggledeaf`, `starttalking` and `stoptalking` (the same names as the official Mumble client's `rpc` commands), plus `show`, `hide`, `togglewindow`, `open <mumble://…>` and `status` (your own state as `key=value` lines, one value with `status muted`, or JSON with `status --json`). `mumcord rpc --help` lists them with the exit codes.

For push-to-talk, bind `starttalking` to the key press and `stoptalking` to the release. Also new: `mumcord --version`, `mumcord --help` and `mumcord --hidden` (start without the window).

## Per system

- **deb, rpm, AUR, FreeBSD package:** `mumcord rpc …`.
- **AppImage:** `Mumcord.AppImage rpc …` works, but each call unpacks the AppImage first; for push-to-talk use D-Bus.
- **macOS:** `/Applications/Mumcord.app/Contents/MacOS/mumcord rpc togglemute`.
- **Windows:** `mumcord-rpc.exe` next to `Mumcord.exe` takes the same commands without the word `rpc` and prints into Command Prompt and PowerShell (`mumcord-rpc status`). It is signed like the app.
- **D-Bus (Linux and FreeBSD):** while remote control is on, Mumcord offers `app.mumcord.client.RemoteControl` on your session bus with the same commands and rules (`Mute`, `ToggleMute`, `StartTalking`, `StopTalking`, `ShowWindow`, `OpenUrl`, …) and your state as properties with change signals. The settings card shows "D-Bus: ready". A D-Bus call needs no program start, so push-to-talk is fast also with the AppImage.

## When a command fails

Exit code 3 means Mumcord is not running or **Allow remote control** is off; 4 means the command would open the microphone and that is not allowed; 5 means you are not in voice; 6 means push-to-talk is not your talk mode. The [guide](https://github.com/Mumcord/mumcord/blob/main/docs/remote-control.md#troubleshooting) lists all codes.
