# Epic 3: Comfort and polish (0.5.0)

**Status: released as 0.5.0.** Epic 3 collects the comfort features: communication, voice and audio, servers and identity, and peer-to-peer. Everything is client-only and works against an unmodified standard Mumble server. The overview issue is [#63](https://github.com/Mumcord/mumcord/issues/63). See also the [Roadmap](Roadmap).

![Mumcord 0.5.0 main window](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/main-dark.png)

## Communication

| Feature | Details |
|---|---|
| Notification centre (#143) | One list for mentions, replies, requests and invites. [More](Notifications-and-Do-Not-Disturb) |
| Private messages from everyone / friends / nobody (#141) | [More](Blocking-and-Private-Messages) |
| Block users and revoke chat consent (#140) | [More](Blocking-and-Private-Messages) |
| `@all` and `@channel` mentions (#70) | Typing `@` suggests them. They are plain text, so other Mumble clients just see the words. |
| Whisper and shout (#67) | [More](Hotkeys-and-Whisper) |
| Messages overview | All private conversations from all servers in one list |
| Audio and music links | Inline audio player for direct audio file links; music cards for Spotify, SoundCloud, YouTube Music and others |
| Hidden previews | A quiet line says what was hidden when link previews are off |

## Voice and audio

| Feature | Details |
|---|---|
| Quick device switching (#153) | Right-click the microphone or headphones button |
| Low-latency mode (#156) | [More](Channel-Audio-Profiles) |
| Connection quick panel (#155) | [More](Channel-Audio-Profiles) |
| Hang-up button menu (#154) | **Leave voice** keeps chat working; disconnect from one or all servers |
| Audio profile per channel | [More](Channel-Audio-Profiles) |
| Do Not Disturb (#69) | [More](Notifications-and-Do-Not-Disturb) |
| Global hotkeys (#64) | [More](Hotkeys-and-Whisper) |
| Full tray menu (#65) | [More](Notifications-and-Do-Not-Disturb) |
| Noise suppression levels | Light, Standard, Advanced (AI, Beta), Off |

## Servers and identity

| Feature | Details |
|---|---|
| Public server browser (#68) | [More](Server-Browser) |
| Import from the official Mumble client (#66) | [More](Settings-and-Setup-Wizard) |
| Server info panel (#147) | Version, limits, your permissions, TLS certificate, relay state |
| Add and edit server dialog (#151) | Four tabs and a Test connection button |
| Identity manager (#148) | Several certificates |
| Channel password labels (#146) | Shows which channel a password is for |
| Run the setup wizard again (#149) | [More](Settings-and-Setup-Wizard) |
| `mumble://` link cards | Join or add a server straight from a chat message |

## Connectivity

| Feature | Details |
|---|---|
| Community relay, mumpeer (#62) | [More](Community-Relay) |

## Also in 0.5.0

- Redesigned settings window and setup wizard: [Settings and setup wizard](Settings-and-Setup-Wizard).
- Watch party and screen share in the main window, with pop-out and Full HD: [Watch party and screen sharing](Watch-Party-and-Screen-Share).
- In-app updates: [Updates](Updates).
- Licences window, a portable Windows zip, a wider channel tree and a new logo.

## Developer

- Packet inspector (#60, since 0.4.3): [Packet inspector](Packet-Inspector). It now follows new packets and captures only while its window is open.
- Message cards (#72, since 0.4.3): [Message cards](Message-Cards).
