# Positional audio (Beta)

Positional audio places the voices of people who play the same game around you. A teammate on your left is heard from the left, and someone far away is quieter. It is marked **Beta** because the result depends on the game and its plugin support.

## What you need

- **A game that shares its position.** Games tell Mumcord where you are in one of two ways:
  - **Mumble Link:** built into some games and available as mods for others.
  - **Official Mumble game plugins:** small programs written for the official Mumble client that read your position from the game. See [Which games work](#which-games-work).
- **Everyone you want to hear this way needs it too.** Each person must play the same game, be in the same channel on the voice server and send their position. Mumcord and the official Mumble client work together. People without positions are heard normally.
- **Positional audio switched on.** It is off by default.

Voices are placed in 3D, so headphones give the best result.

## Turn it on

1. Open **Settings > Gaming & Overlay > Positional audio**.
2. Switch on **Positional audio**. You can also switch it in the quick settings, or with the **Toggle positional audio** hotkey from inside a game.
3. Start your game. The line **Positions from: ...** shows which source and game deliver your position. It says **No game detected** until a game shares one.

Two distances shape what you hear:

- **Full volume up to (metres)**
- **Silent beyond (metres)**

Enter distances in metres: the minimum at least 0, the maximum at least 1 above the minimum and at most 1000. Games use their own units; Mumcord treats them as metres, as Mumble does.

When someone around you sends a position, a small **3D** icon appears next to them in the channel tree and member list (tooltip: **Positional audio active**). Yours shows while Mumcord sends your position.

## Positional audio viewer (Beta)

The viewer shows whether it works and where the people you hear are.

Open it with **Show viewer** in Settings > Gaming & Overlay > Positional audio, from the Beta group of the quick settings, or with the **Open positional audio viewer** hotkey.

- **Map:** you are in the centre with your view cone, and the full-volume and silent distances are drawn as rings. Switch the **Map orientation** between **Facing up** and **North up**. A person who is talking gets a ring.
- **List:** the same information as text, for example "ahead left, 12 m", with who is talking, who is out of range and who was last heard a few seconds ago. Screen readers get the same text.
- **Details:** your own raw game data (your position and direction, camera position and direction, game context and identity), like the viewer in the official Mumble client. This is useful when asking game or plugin authors for help.
- **Who appears:** only people in the same game on your voice server whose voice carries a position. A position arrives only while the person talks, so they fade after 3 seconds of silence and disappear after 30 seconds. Nothing is stored. People you only listen to through [listening to channels](Listening-to-Channels) never appear.
- **No game yet:** the viewer says **Waiting for a game with Mumble Link** and offers **Game plugins...** and **Learn which games work** (this page). It also works when you are not connected to a server, so you can check your own game alone.

## Hotkeys

Both actions are in **Settings > Hotkeys** and start without a key, so they never clash with game controls:

- **Toggle positional audio:** turns positional audio on or off from inside a game. Settings, quick settings and an open viewer follow, and screen readers hear "Positional audio on" or "Positional audio off".
- **Open positional audio viewer:** brings Mumcord to the front with the viewer, or closes it again.

See [Hotkeys, whisper and shout](Hotkeys-and-Whisper) for setting keys and for Wayland notes.

## Which games work

Any game or mod that writes **Mumble Link** works without a plugin, for example Guild Wars 2 (built in) and Minecraft with a Mumble Link mod.

For other games, Mumcord uses the **official Mumble game plugins**. Mumble's plugin list names the supported games. Mumcord's own checks covered, among others, Team Fortress 2 (Source Engine), Grand Theft Auto V, Rocket League and Among Us. Results depend on each game and its plugin, and a plugin that is broken in the official Mumble client is broken here too.

### Game plugins

Manage them in **Settings > Gaming & Overlay > Game plugins**.

- Mumcord lists plugin files from its own game plugin folder and from an existing Mumble installation. Listing only reads the files; it runs nothing.
- Each file asks for your confirmation once before it first runs (file, folder and size are shown). A file that changes later asks again.
- Game plugins run in their own helper process, only while positional audio is on. A faulty plugin cannot close Mumcord; it is turned off and the row says **Stopped after a crash** or **Not responding**.
- Game plugins are **not sandboxed** and read the game's memory. Some anti-cheat systems may flag this. Turn plugins off for games with strict anti-cheat.
- Only one position source is active at a time: the first one that finds a game.
- Other Mumble plugins that do more than positional audio are under **Settings > Plugins > Mumble plugins**; see [Plugins](Plugins#mumble-plugins-beta).

## Platforms

- **Windows and Linux:** Mumble Link and game plugins. Most official game plugins exist only for Windows.
- **macOS:** works with games that use Mumble Link. Few macOS games do, and the official game plugins are almost all Windows-only.
- **FreeBSD:** positional audio is included on a best-effort basis.

## Troubleshooting

**The row says "No game detected" or the viewer waits for a game**
- Check the game shares a position: it needs Mumble Link or a game plugin. Start the game after switching positional audio on, or restart it.
- Open **Settings > Gaming & Overlay > Game plugins**. A plugin marked **Needs your confirmation** or **Changed since you approved it** must be turned on and confirmed. **Incompatible** or **Cannot be loaded** plugins cannot be used (see [Troubleshooting](Troubleshooting#mumble-plugins-and-game-plugins)).
- If a plugin was **Stopped after a crash**, turn it on again.

**I hear no direction**
- Use stereo headphones.
- Everyone must be in the same game and the same channel, with positional audio on. In the viewer, see whether the person appears; they only appear while they talk.
- Check the distances: beyond **Silent beyond (metres)** a voice is silent, and a very large **Full volume up to** gives no difference with distance.

**Others do not hear me positionally**
- Check that **Positions from** shows your game, and that the **3D** icon shows next to your name.
- They need positional audio switched on, and must play the same game.

**A game's anti-cheat complains**
- Turn off the game plugin for that game, or use Mumble Link if the game offers it.

**Still stuck:** see [Troubleshooting](Troubleshooting) and open an issue at [github.com/Mumcord/mumcord/issues](https://github.com/Mumcord/mumcord/issues). Please include what **Details** in the viewer shows about your game.

## Privacy

Positional audio is **off by default**. When you turn it on, Mumcord tells the voice server which game you play and sends your in-game position together with your voice. This is Mumble's standard positional audio, so the server and the other people on it who receive your voice can see it. The viewer stores nothing.

- Positions go only through the voice server you are connected to, not to anyone else, and only while positional audio is on.
- The viewer shows only what Mumcord already receives in other people's voice. People you only listen to from another channel, other games and other servers never appear.
- Mumcord needs nothing on the server, so it works with a standard Mumble server.

See also [Privacy and code signing](Privacy-and-Code-Signing).
