# Settings and setup wizard

## Settings window (0.5.0)

Settings has ten groups with section cards. **Search** finds settings by name, description or synonym. Badges mark **Beta**, **Changed** and **Recommended** settings, and **Reset section** (with a confirmation) restores a section's defaults.

![Settings search](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/settings-search-dark.png)

**Sounds** (Settings > Voice & Audio) has the **Sound theme** switch (Classic or Rich, with a preview; new profiles start with Classic since 0.6.1) and one switch per sound. **Film grain** is in Settings > Appearance; see [Themes](Themes#film-grain). **Plugins** have their own page in Settings; see [Plugins](Plugins).

Related pages: [Updates](Updates), [Plugins](Plugins), [Hotkeys and whisper](Hotkeys-and-Whisper), [Community relay](Community-Relay), [Blocking and private messages](Blocking-and-Private-Messages).

## Setup wizard

The first-start wizard offers **setup styles** (presets) such as a quiet voice chat or a music setup. It uses the same settings as the settings window. The language is picked from a searchable list showing each language's own name.

![Wizard setup styles](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/wizard-setup-style-dark.png)

**Run setup wizard again** (Settings > About) goes through the setup once more to review microphone, privacy choices, update check and talk mode. It skips the identity step, so your certificate, registered name and permissions on servers cannot change by accident.

## Import from Mumble

If the official Mumble client (1.4 or 1.5) is installed, the wizard starts with an optional step that copies your favourites, saved passwords, client certificate (as a new identity, so you keep your registered name), audio devices and push-to-talk setup.

![Import from Mumble](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/mumble-import-wizard-dark.png)

## Servers and identity

- The add/edit server dialog has four tabs: **Connection**, **Identity**, **Passwords**, **Behaviour**, with inline validation and a **Test connection** button.
- **Settings > Identity** manages several client certificates: create, import (PKCS#12), rename, export, details and delete.
- Saved channel passwords show which channel they belong to.
- The server info panel (server header menu > Server info) shows version, limits, your permissions and the TLS certificate.

![Server dialog](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/server-dialog-connection-dark.png)

## About and licences

**Settings > About > Show third-party licences** opens a window listing every component with its licence; search by name or licence, expand a row for the full text. Mumcord itself is AGPL-3.0.

![Licences window](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/licences-window-dark.png)

## New logo

0.5.0 has a new logo: a lavender M formed by two people on a deep violet tile. It is used for the app icon, installers, tray and update dialog.
