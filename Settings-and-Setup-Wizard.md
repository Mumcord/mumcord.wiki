# Settings and setup wizard

## Settings window (0.5.0)

Settings has ten groups with section cards. **Search** finds settings by name, description or synonym. Badges mark **Beta**, **Changed** and **Recommended** settings, and **Reset section** (with a confirmation) restores a section's defaults.

![Settings search](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/settings-search-dark.png)

**Sounds** (Settings > Voice & Audio) has the **Sound theme** switch (Classic or Rich, with a preview; new profiles start with Classic since 0.6.1) and one switch per sound. **Film grain** is in Settings > Appearance; see [Themes](Themes#film-grain). **Plugins** have their own page in Settings; see [Plugins](Plugins). Since 0.11.0 **Recording** has its own page ([Call recording](Call-Recording)), Settings > Chat & Notifications has the **Read aloud** card ([Read aloud](Read-Aloud)), and Settings > Voice & Audio has the **Remote control** card below Hotkeys ([Remote control](Remote-Control)), **Also remove other apps' sound** below **Echo cancellation** and the **Listened channels** setting ([Listening to channels](Listening-to-Channels)).

Related pages: [Updates](Updates), [Plugins](Plugins), [Hotkeys and whisper](Hotkeys-and-Whisper), [Community relay](Community-Relay), [Blocking and private messages](Blocking-and-Private-Messages).

## Setup wizard

The first-start wizard offers **setup styles** (presets) such as a quiet voice chat or a music setup. It uses the same settings as the settings window. The language is picked from a searchable list showing each language's own name.

![Wizard setup styles](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/wizard-setup-style-dark.png)

**Run setup wizard again** (Settings > About) goes through the setup once more to review microphone, privacy choices, update check and talk mode. It skips the identity step, so your certificate, registered name and permissions on servers cannot change by accident.

## Import from Mumble

If the official Mumble client (1.4 or 1.5) is installed, the wizard starts with an optional step that copies your favourites, saved passwords, client certificate (as a new identity, so you keep your registered name), audio devices and push-to-talk setup.

![Import from Mumble](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/mumble-import-wizard-dark.png)

## Servers and identity

- The add/edit server dialog has four tabs: **Connection**, **Identity**, **Passwords & tokens**, **Behaviour**, with inline validation and a **Test connection** button.
- **Server address and DNS SRV records (0.10.0):** a server that publishes a `_mumble._tcp.<domain>` record can be added with just the domain, as in the official Mumble client. For an address without a port Mumcord looks up the record and connects to the host and port it names (by priority and weight, trying the next one if a target cannot be reached); without a record it uses port 64738 as before. An explicit port other than 64738 skips the lookup. This also applies to `mumble://` links without a port, reconnects, **Test connection** and the online status in the server list. The trusted certificate stays tied to the saved server, so a changed certificate still asks.
- **Access tokens (0.10.0):** the **Passwords & tokens** tab lets you add the access tokens a server owner gives you, for example for a moderator role or a private channel, each with an optional name that stays on your device. Tokens are kept in your system's secure storage, sent on every connect and, when you save, at once to a server you are connected to. They are listed masked and never shown again, so to change one, remove it and add the new one; a token already in the list is refused.
- **Settings > Identity** manages several client certificates: create, import (PKCS#12), rename, export, details and delete.
- Saved channel passwords show which channel they belong to; they are listed as their own group below the access tokens.
- **Local mutes (0.10.0):** Settings > Chat & Notifications > Local mutes has **Forget local mutes when Mumcord starts**. With it on, every local mute on all your servers is cleared once at each start; volumes, screen-share sound volumes, blocked people and friends stay. It is off by default, takes effect at the next start, and reconnecting never clears a mute.
- **Send to your phone… (0.10.0):** Settings > Account & Identity shows the identities you pick, and optionally your server list, as a loop of QR codes with an 8-digit code to type on the phone, valid for 2 minutes. It is meant for the Mumcord Mobile app (see [Installation](Installation#phone-app-mumcord-mobile)). Nothing is sent over a network, and saved server passwords and channel access tokens are never included.
- The server info panel (server header menu > Server info) shows version, limits, your permissions and the TLS certificate.

![Server dialog](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/server-dialog-connection-dark.png)

## About and licences

**Settings > About > Show third-party licences** opens a window listing every component with its licence; search by name or licence, expand a row for the full text. Mumcord itself is AGPL-3.0.

![Licences window](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/licences-window-dark.png)

## New logo

0.5.0 has a new logo: a lavender M formed by two people on a deep violet tile. It is used for the app icon, installers, tray and update dialog.
