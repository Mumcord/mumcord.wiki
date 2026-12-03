# Read aloud

Since 0.11.0 Mumcord can read new chat messages and events out loud with a voice that is already installed on your system. It is **off by default**.

## Turning it on

- **Settings > Chat & Notifications > Read aloud**, or the **Read aloud** switch in the quick settings.
- Choose the voice, speed and volume and try them with **Test**.
- It reads messages in your own channel and your private messages, or only messages that mention you, with the sender's name first.
- **What to read** adds events, each with its own switch: someone joining or leaving your channel (on by default; several at once become "Several people joined or left."), someone starting a screen share or watch party there, and server and system messages (a message from the server, being moved by someone else, being kicked or banned, the connection being lost and back). Events are read only for the server you are in by voice.

## How it reads

- Links are read as "link", pictures and files are named instead of described, and long messages are cut after 300 characters.
- Floods are limited: at most five messages wait, three per person in ten seconds, and nothing older than 30 seconds is read.
- Do Not Disturb and deafen keep it quiet.
- While a message is read and its chat is on screen, it is marked with a small "Reading aloud" pill with **Skip** and **Stop all**; messages that wait say "Waiting to be read".
- The hotkey **Stop reading aloud** stops it and empties the queue: Ctrl+Shift+S while Mumcord is in front, or your own key that works everywhere (see [Hotkeys](Hotkeys-and-Whisper)). Turning read aloud on says once which key stops it.

## Screen readers

A message or join that is read aloud is not announced to the screen reader a second time. When a screen reader is running (NVDA, JAWS or Narrator on Windows, VoiceOver on macOS, Orca on Linux and FreeBSD desktops that say so), the card says that Mumcord reads each message only once, with the voice chosen there. Settings > General > Accessibility points to the Read aloud card.

## Privacy

Nothing leaves your computer: the text goes only to the system's own speech service (Speech Dispatcher on Linux and FreeBSD, the Windows and macOS speech engines). It is kept in memory only while it waits to be read, and logs never contain the spoken text or names.

## Switch is greyed out

Without a speech service or a voice the switch is disabled with the reason and a **Check again** button. On Linux and FreeBSD install Speech Dispatcher and a voice, then choose **Check again**; see [Troubleshooting](Troubleshooting#read-aloud-is-greyed-out).
