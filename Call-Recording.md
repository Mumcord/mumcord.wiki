# Call recording

Since 0.11.0 you can record the call you are in, on your own computer. Nothing is ever uploaded.

## Starting and stopping

- The round **record button** in the voice bar, **Start recording…** in the voice menu next to the hang-up button, or the hotkey **Start / stop recording** (not set by default; see [Hotkeys](Hotkeys-and-Whisper)).
- A red strip shows the running time with a **Stop** button; afterwards "Recording saved" offers **Open folder**.
- Before the first recording a short notice explains that recording other people can need their consent. In many countries it does, and you are responsible for that and for what you do with the files.

## What is recorded

- Everyone you hear in your own channel and your own voice, as the others hear it.
- Not recorded: listened channels, whispers, notification sounds and people you muted. Local volume sliders do not change the recording.
- **One file** (the default): one Opus (small, the default) or WAV (lossless) file, named after the server, the date and the channel.
- **One file per person**: one file for you and one for each person in your channel or who speaks to it, named after the person, in a folder named after the date and the channel. All files start when the recording started and end when it stopped, with silence while someone was away or quiet, so they line up in any audio editor. Up to 32 people get their own file; the strip says so if more join.
- An hour takes about 30 MB as Opus and about 350 MB as WAV (per person in one-file-per-person mode). The start dialog shows this.

## Where the files go

Recordings are saved in "Mumcord recordings" in your Music folder (portable Windows: a "Recordings" folder next to the portable data). On Linux, macOS and FreeBSD only your own user can read them. **Settings > Recording** holds the format, the folder, the default (one file or one file per person) and **Ask before each recording**.

## The REC marker

While you record, Mumcord sets Mumble's standard recording flag, so everyone on the server, also people on the official Mumble client, sees a REC marker next to your name. This cannot be switched off. Mumcord also shows that marker for anyone else who records.

## Good to know

- Recording is not offered on servers that forbid it. If a server stops allowing it while you record, Mumcord stops and saves the recording so far when it reconnects.
- Recording stops cleanly when the drive is almost full, keeps going through a reconnect, and a recording interrupted by a crash is repaired at the next start.
- FLAC is not offered; Opus and WAV are the two formats.
