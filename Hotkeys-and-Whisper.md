# Global hotkeys, whisper and shout

## Global hotkeys

**Settings > Hotkeys** has keys beyond push-to-talk: mute microphone, deafen, Do Not Disturb, join / leave voice, switch voice server, switch to a channel (also on another connected server), back to previous channel, show / hide the member column, open quick settings and open Mumcord, and since 0.11.0 **Toggle positional audio**, **Open positional audio viewer**, **Start / stop recording** and **Stop reading aloud**. Nothing is set by default except **Stop reading aloud** (Ctrl+Shift+S while Mumcord is in front), and keys apply on every server.

**Back to previous channel** (0.10.0) takes you back to the channel you were in before the current one, whether you moved yourself or someone moved you. It works on the server you are in voice on, otherwise on the one shown, and is also an entry in each server's menu. Mumcord remembers the previous channel per server until you disconnect. When there is none yet, it was deleted, or you may no longer enter it, a notice says so.

![Hotkeys settings](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/settings-hotkeys-dark.png)

- Click a key field and press the combination. **Esc** cancels, **Backspace** clears.
- A combination already in use shows a conflict with **Assign here**, which moves it.
- Mumcord's own shortcuts (Ctrl+Shift+M, Ctrl+Shift+N, Ctrl+K, Ctrl+F, Ctrl+W) are refused.
- **Reset all hotkeys** clears them.
- Keys work in the background on Windows, macOS and X11. On Wayland the desktop asks once to allow them; compatibility mode (X11) is the fallback. Without background support they work only while the Mumcord window is in front.

**Positional audio hotkeys** (0.11.0, Beta): **Toggle positional audio** switches positional audio on or off from inside a game (Settings, quick settings and an open viewer follow, and screen readers hear "Positional audio on" or "off"). **Open positional audio viewer** brings Mumcord to the front with the viewer, or closes it again. Both start without a key, so they never collide with game controls. Settings > Gaming & Overlay > Positional audio shows the toggle's key with a **Change…** button that leads here.

**Recording and read aloud** (0.11.0): **Start / stop recording** starts or stops a [call recording](Call-Recording); **Stop reading aloud** stops [read aloud](Read-Aloud) and empties its queue.

**No global shortcuts on your desktop?** On Sway, Hyprland and other Wayland desktops without the global-shortcuts portal, bind the desktop's own key to a [remote control](Remote-Control) command (0.11.0) such as `mumcord rpc togglemute`, or `starttalking` and `stoptalking` for push-to-talk.

## Whisper and shout

Talk to chosen people, or to everyone in a channel (optionally with sub-channels, linked channels or one group), without moving there.

![Whisper and shout targets](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/whisper-setup-dark.png)

- Set targets in **Settings > Voice > Whisper and shout targets**, or use **Whisper to…** in the menu of a person or channel. Each target can get a hold-to-talk key.
- While you whisper, a banner above the chat says to whom, with **Stop**.
- People who whisper or shout to you are marked in the channel tree and member list.
- It uses Mumble's standard voice targets, so it works on any Mumble server and with the official client. The server's Whisper permission is respected.
- On native Wayland sessions the target keys are not available yet; compatibility mode offers them.

![Whispering](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/whisper-live-dark.png)
