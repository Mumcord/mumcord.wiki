# Plugins

Since 0.6.0 Mumcord has **plugins**: small, optional add-ons that give Mumcord new features, such as polls, dice rolls, a pet or a remote for a music bot. This is Epic 3.1 (plugin system). Plugins run only in your Mumcord; the Mumble server needs nothing, and people on the official Mumble client see at most a plain text line.

- **What each plugin does:** [plugin wiki](https://github.com/Mumcord/plugins/wiki)
- **All official plugins, signed:** [registry](https://github.com/Mumcord/plugins/tree/main/plugins)
- **Writing your own plugin:** [plugin docs](https://mumcord.github.io/plugins/docs/)

## Official plugins

| Plugin | What it does | Open in Mumcord |
|---|---|---|
| [Poll](https://github.com/Mumcord/plugins/wiki/Poll) | A question with 2 to 10 options and live results; people without Mumcord can vote with `!poll 1` | `mumcord://plugins/poll` |
| [Dice roller](https://github.com/Mumcord/plugins/wiki/Dice-roller) | `/roll d20`, `2d6+3`, advantage and disadvantage; rolls are made together so nobody can cheat | `mumcord://plugins/dice` |
| [Echolings](https://github.com/Mumcord/plugins/wiki/Echolings) | A small pet in your Plugins strip that friends can visit, with two mini-games | `mumcord://plugins/echolings` |
| [Mumbot Music](https://github.com/Mumcord/plugins/wiki/Mumbot-Music) | A remote for a Mumbot music bot: now playing, skip, volume, queue | `mumcord://plugins/mumbot-music` |
| [EVE Fit](https://github.com/Mumcord/plugins/wiki/EVE-Fit) | EVE Online fits pasted into the chat become a ship card with the full fitting view | `mumcord://plugins/eve-fit` |

A `mumcord://plugins/<id>` link opens the plugin's details in Browse. It never installs anything by itself.

## Using plugins

- **Settings > Plugins** has the tabs **Installed**, **Browse**, **Updates**, **Repositories** and, with Developer mode on, **Developer**. No plugin is installed by default.
- Installing shows an **install prompt** in plain language: what the plugin wants to do, each permission marked green, yellow or red, required ones fixed and optional ones as switches. You can change permissions later.
- Plugins appear in the **Plugins strip** under the channel list, as cards in the chat, as slash commands such as `/roll`, as a small badge next to names, in profile cards and in a person's right-click menu.
- **Updates** install automatically by default; an update that asks for more permissions or comes from another author waits for your approval. You can also choose "notify only" or "off", or pin a plugin to its version.
- **Turn off all plugins** in Settings > Plugins or in the command palette (Ctrl+Shift+P, Cmd+Shift+P on macOS). Starting Mumcord with `--no-plugins` loads none.
- **Third-party repositories** (up to 10) are added in Settings > Plugins > Repositories. Their plugins are labelled "Unofficial".
- **Developer mode** (Settings > Advanced & Developer) adds the Developer tab to load a plugin from a folder. Authors install the tools with `cargo install mumcord-plugin`.

## New in 0.7.0: plugin API 1.1

Plugins built for API 1.1 (needs Mumcord 0.7.0 or newer; older plugins keep working) can show more than cards and badges. Mumcord draws the frame around every surface (plugin icon and name, an "Unofficial" chip where it applies, a close button), so you always know whose content you are looking at.

| Surface | Where it shows |
|---|---|
| Media area (stage) | A shared activity such as a game, as a tab next to screen shares and cameras, with who started it, how many play, a full screen button and "Leave <plugin>". It can pop out into its own window. |
| Apps menu | Up to two items per plugin under a "Plugins" group, also in the command palette (Ctrl+Shift+P) as "Plugin: Item". |
| Side panel | A web page right of the chat in place of the member list, resizable, with a short status line. Only one is open at a time. |
| Dialog | A web page in a modal dialog. Esc closes it. |

Other API 1.1 additions: short plugin **sounds** (only you hear them; Settings > Plugins has volume and mute), **saving files and importing pictures** only right after you click, posting an image to chat, and **game data through the relay** (up to 64 KB per message, end-to-end encrypted; see [Community relay](Community-Relay)).

Plugin web pages are locked down: they reach only the websites the plugin declared and you approved, load no scripts from them, and cannot use the camera, microphone, location, clipboard or downloads. Escape or F6 always returns the keyboard to Mumcord, and a page that stops responding is removed with a Reload button. Plugins from repositories you added can show web pages too, if you allow it.

For authors: [Plugin API 1.1 author guide](https://github.com/Mumcord/mumcord/blob/main/docs/plugins/api-1-1.md). Registry format: [plugin registry format](https://github.com/Mumcord/mumcord/blob/main/docs/plugin-registry-format.md).

## Security score for unofficial plugins

Every **unofficial** plugin (from a third-party repository, or your own developer plugin) shows a **security score** from 0 to 100 in Browse, the Installed list, the install prompt and the plugin's details. **Higher means more risk.**

| Band | Score |
|---|---|
| Low risk | 0 to 29 |
| Medium risk | 30 to 59 |
| High risk | 60 to 100 |

- Official plugins show "Official · reviewed" and no number.
- The score is an **estimate worked out on your computer** from what the plugin asks for (permissions, websites, package size) and who published it (source link, licence, how long its key has been known) plus recent permission changes. It does not read the plugin's code or scan for malware. Nothing leaves your computer, and there is no telemetry.
- The install prompt shows the biggest reasons and the full breakdown, lists every website the plugin talks to, and asks for a tick when needed ("I understand", or "Install anyway" for high-risk plugins).
- Settings > Plugins has a **Plugin safety** switch, "Don't allow high-risk plugins". Updates that add websites or raise the risk wait for your review, which shows the score before and after.
- A plugin with an invalid signature, a revoked version or a website that breaks the rules cannot be installed at all.

How the number is calculated, exactly: [Plugin security score](https://github.com/Mumcord/mumcord/blob/main/docs/plugin-score.md).

## Safety and privacy

- Plugins run in a sealed WebAssembly sandbox with no access to your network, files, microphone, chat text, certificates or passwords beyond what Mumcord offers them, and with limits on memory and time. A plugin that keeps crashing is turned off; your voice is never affected.
- Official plugins are signed and checked on install and after every Mumcord update. A kill switch can disable a harmful plugin, with the reason shown.
- Checking for plugins sends no identifiers and no list of what you have installed. Plugin data stays on your computer. See [Privacy and code signing](Privacy-and-Code-Signing).

## Mumble plugins (Beta)

Since 0.11.0 Mumcord can also run plugins written for the official Mumble client, in the group **Mumble plugins** under Settings > Plugins. They are a separate kind of plugin and work very differently from the Mumcord plugins above:

- **Not sandboxed.** A Mumble plugin is a program with full access to your computer, like any program you install. Mumcord says so before you install one and shows the chip **Native · full access** next to its name. Only install one if you trust its author.
- **Off by default.** Turn on **Allow Mumble plugins** and confirm the warning. `--no-mumble-plugins` starts Mumcord with all of them stopped.
- **Installed only from a file you choose:** **Install from file…** or drop a `.mumble_plugin` bundle or a single library (`.so`, `.dll`, `.dylib`) onto the group. Nothing is downloaded. Every install asks for your consent with the file's fingerprint, and a file that changed afterwards needs your consent again.
- **Own helper process:** a crashing or hanging plugin stops only itself while Mumcord and your call keep running. The plugin never gets your certificate key, passwords, access tokens or chat.
- **What it may do:** read who is on your servers, channels, comments and who is talking, and receive events. More only with its own switch in the plugin's details, all off after install: **Act for me**, **Plugin messages**, **Positional data** and **Audio access** (hear and change your microphone, the voices and the mix, with a little added delay). Since 0.12.0 the **Keyboard** switch works too: the plugin is told about keys you press while the Mumcord window is in front, as in the official Mumble client, but never while you type in a Mumcord text field such as the chat or a password field. Mumcord does not watch keys in other programs and needs no system permission for this. While a plugin receives keys, a keyboard chip in the user panel names it; click the chip to open the plugin's settings.
- **Updates:** a plugin that says an update exists shows the address as plain text with "Copy address"; Mumcord never downloads it.

The switches control what a plugin does through Mumcord; they are not a sandbox. Details: [docs/mumble-plugins.md](https://github.com/Mumcord/mumcord/blob/main/docs/mumble-plugins.md).

## Game plugins

The positional audio plugins for games (Settings > Gaming & Overlay > Game plugins, Beta) run in their own helper process since 0.11.0, only while positional audio is on, so a faulty one can no longer close Mumcord. Listing them runs nothing. A new or changed plugin file asks for your confirmation first, with its file, folder, size and fingerprint; in a Mumble installation only an administrator can change, the confirmation follows Mumble's own updates. Plugins you had turned on before keep working without a question. A plugin that crashes or stops answering is turned off and shows why. Game plugins do not need **Allow Mumble plugins**.

## Plugin problems

- **macOS: Mumcord 0.6.0 closes when a plugin starts** (for example Echolings). 0.6.1 fixes it; update Mumcord.
- A plugin misbehaves: switch it off in Settings > Plugins > Installed, or turn off all plugins. Its diagnostics are on the same page.
- Mumcord does not start after installing a plugin: start it once with `--no-plugins`, then remove the plugin. For a Mumble plugin or game plugin, use `--no-mumble-plugins`.

Settings > Plugins > Installed also lists plugins that were refused when they were loaded, with the reason. The plugin system talks to other Mumcord users over Mumble's standard plugin data channel; see [Plugin data protocol](Plugin-Data-Protocol).
