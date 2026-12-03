# Listening to channels

Since 0.11.0 you can hear another channel's voices without leaving your own. Your voice still only goes to your own channel. This uses Mumble's standard channel listeners, so it works with any unmodified Mumble server from 1.4 on, and people in that channel see you as a listener, as in other Mumble clients.

## Start and stop

- **Listen to channel** in a channel's right-click menu, or the **Listen** button next to the channel name.
- A listened channel shows an accent bar and an ear in the channel list. The ear opens **Stop listening**.
- You can listen to several channels at once. The choice is remembered per server and comes back after reconnecting or restarting.
- If the server refuses (no permission, its listener limit, or a server older than Mumble 1.4), a notice says why.
- Listening and [following](Features#channels-and-chat) are separate: following a channel lets you read along in its chat and stays silent.

## Volume

- Each listened channel has its own volume: the ear in the channel list, or the channel's right-click menu under **Stop listening**, opens a slider from 0 % ("Muted": you keep listening but hear nothing) to 150 %. The ear shows the figure whenever it is not 100 %.
- The volume multiplies with each person's own volume and is remembered per server and channel, also after you stop listening. Nobody else sees it.

## Quieter while your channel talks

- **Lower while my channel talks** is on by default for every listened channel and can be switched off per channel next to its volume.
- How far they drop is one setting: **Listened channels** in Settings > Voice & Audio (10–80 % of the channel's own volume, default 30 %).
- Listened channels fade down when someone in your channel starts talking, you included, and come back shortly after the last word.

Listened channels are not part of a [call recording](Call-Recording).
