# Channel audio profiles and voice quality

## Audio for this channel

**Audio for this channel…** in the channel-name menu (and **My audio profile** in Channel info) sets Music quality, low-latency mode and a bitrate cap for one channel. Quick presets: **Voice**, **Music** and **Jam**. Each value can also follow the global setting.

![Channel audio profile](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/channel-audio-dark.png)

- The profile applies when you join the channel; your normal settings return when you leave. Global settings are never changed.
- Channels with a music or low-latency profile show a note or lightning badge in the header, and the connection info marks values that come from the profile.
- The server's bandwidth limit still wins.
- Profiles stay on this device, per server. Nothing is sent to the server.

## Low-latency mode (Beta)

For playing music together (Settings > Audio): 10 ms low-delay Opus packets, a minimal jitter buffer, small device buffers and no echo cancellation, noise suppression or automatic volume. It switches live without reconnecting and shows an estimate of the mouth-to-ear latency. It needs more bandwidth and can glitch on Wi-Fi; headphones are recommended.

![Voice quality panel with low latency on](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/quick-panel-low-latency-on-dark.png)

## Voice quality quick panel

Right-click the connection info button (or press the menu key on it, or use the small arrow) to open **Voice quality**: the bitrate slider with the server limit and the bitrate being sent, and the Music quality switch. These are the same settings as in Settings > Audio.

![Connection quick panel](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/connection-quick-panel-dark.png)

## Quick audio popovers

Right-click the microphone or headphones button to choose devices and set volumes. Left-click still mutes or deafens. Right-click the hang-up button for **Leave voice** (stay connected so chat keeps working) or to disconnect.

![Microphone popover](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/audio-popover-input-dark.png)

## Noise suppression levels

**Settings > Voice** offers four levels: **Light** (lowest CPU), **Standard** (default), **Advanced (AI)** (Beta, removes more noise for about three times the CPU) and **Off**.
