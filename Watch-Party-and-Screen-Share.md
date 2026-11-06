# Watch party and screen sharing

Both features are for Mumcord users in the same channel. Version 0.5.0 moves them from floating widgets into the main window.

## Start them

Open the **Apps** menu next to the image button in the message composer: **Share screen** and **Watch together**. There is no separate Share screen button at the top right any more.

![Apps menu in the composer](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/chat-apps-menu.png)

A slim banner at the top of the channel chat shows a running share or party with a **Watch** or **Join** button.

## Screen sharing

![Screen share viewer](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/screen-share-viewer-dark.png)

**Viewing.** The share opens in the **main column**:

- Header with the sharer, LIVE, the window or screen they picked and since when.
- Chips for resolution, frame rate, bitrate, connection path and sound.
- A **Stream details** popover (codec, delay, dropped frames).
- Bottom overlay with the volume of the shared sound, **Fit / Fill / 1:1** and **Stop watching**. Since 0.6.1 this volume is separate from the sharer's voice volume and is remembered per person.
- The right column lists **Watching (n / 8)** with the frame rate each viewer gets.

**Sharing.** You get a **control bar at the top of the chat**: LIVE, elapsed time, source and quality, Pause, Sound, Change window, Viewers and Stop.

![Sharer control bar](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/screen-share-sharer-dark.png)

**Quality.** The default is **Full HD (1080p at 30 frames per second)**, with 720p and lower steps when a viewer's connection is slower. Mumcord lowers the quality for everyone when the slowest viewer needs it and raises it again later.

**Sound.** Since 0.7.0 screen sharing can include sound on Windows 10 (2004 or newer), macOS 13 or newer and Linux with PipeWire. Sharing a whole screen shares all sound except Mumcord's own; sharing a window shares that app's sound. Where it is unclear which app you mean (always on Wayland), Mumcord asks "Which app's sound?". Where sound cannot be shared the switch is off and says why.

**Connection.** Sharing uses a direct connection between people, or a [community relay](Community-Relay) when the server has one.

### Screen sharing in 0.7.0

- **Start dialog.** Sharing first opens a short dialog: resolution, frame rate, what to optimize for (balanced, sharp text or smooth motion), codec and an upload limit. It shows what viewers get and whether the share goes once through the relay. "Use these settings next time" keeps your picks. The new **Settings > Screen sharing** tab holds the defaults.
- **AV1 and VP9.** Mumcord checks which encoders work and uses AV1 on the graphics card, AV1 on the processor (up to 1080p30, not on battery) or VP9. Watching plays AV1 on every computer. A share switches to VP9 while someone with an older Mumcord watches, and back when they leave.
- **Through the relay.** When the relay offers it, your share is uploaded once and sent to every viewer, so up to the relay's limit (25 by default) can watch without costing you more upload. It is end-to-end encrypted. Without it, each viewer gets their own copy (up to 8), and a notice says so.
- **Sharer bar.** Shows quality, encoder ("AV1 · hardware", "VP9 · CPU"), relay or direct and what the sound carries. The Quality menu changes resolution and frame rate without restarting the share.
- **Viewers** see codec and path (for example "AV1 · via relay") and can cap their frame rate (Auto, up to 30, up to 15). The viewer list shows each viewer's received quality and a "Slow connection" badge.
- **Taller or smaller picture.** Drag the handle between picture and chat (or use the arrow keys); it snaps at a third, half and two thirds.
- **Plugin activities and cameras** share the media area with screen shares as tabs (Alt+1 to Alt+9); see [Plugins](Plugins) and [Cameras](Cameras).

## Watch together

![Watch together cinema view](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/watch-together-dark.png)

- Opens a **cinema view** in the main column: 16:9 player with the channel chat below.
- Overlay controls: title, who added it, who is in control, sync pill, play/pause, next, seek bar, volume, time, full screen.
- Leave the view and a **mini player** stays docked at the top of the chat.
- **Playlist:** shows what plays and what comes next, with thumbnails and who added each entry. Paste a link with Ctrl+V, drag to reorder, or use Alt+Up / Alt+Down and the menu.
- **Who's watching:** each person with their state: in sync, buffering, or N seconds behind.
- Needs **Settings > Privacy > Show link previews and embeds** on; otherwise the entry stays listed but disabled, with a link to the setting.

## Pop-out window

A watch party and a watched screen share can each open in a window of their own (for example on a second monitor). Size, position and always-on-top are remembered. Closing the window or using **Pop back in** docks the view again; it never stops the party or the watch.

## Keyboard

Both views share keys: **Space**, **Left/Right**, **M**, **F**, **1** and **Esc**. Overlays fade in on hover, focus or pause and stay visible with reduced motion.
