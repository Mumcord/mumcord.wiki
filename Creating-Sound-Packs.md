# Creating Sound Packs

Mumcord (0.14.0 and newer) can play its notification sounds from a **sound pack**: one file that holds new sounds for joins, leaves, messages, mentions and the other events in **Settings > Notifications**. You can make your own pack, try it in Mumcord and share it with friends. If you only want to change one or two sounds, you don't need a pack at all: see [Replacing a single sound](#replacing-a-single-sound).

Mumcord comes with three packs, **Lo-fi**, **Retro Arcade** and **Calm**, next to the built-in sound themes **Rich** and **Classic**. New installs start with Lo-fi; profiles from before 0.14.0 keep the theme they had. The bundled packs are good examples of what a pack can look like; see [The bundled packs](#the-bundled-packs-lo-fi-retro-arcade-and-calm).

## What a sound pack is

A sound pack is a zip file with the extension `.mcsounds` (a plain `.zip` works too). Inside, right at the top level, there are:

- a small text file `manifest.json` with the pack's name, author and version, and
- one audio file per sound, named after the sound: `user_joined.ogg`, `mention.wav`, `message.mp3` and so on.

A pack does not need to have all sounds. Every sound it leaves out comes from the built-in theme you pick as its **fallback** (Rich or Classic). So a pack with only a new mention sound is a perfectly good pack.

Which sound plays for an event, from first to last choice:

1. your own file for that event, if you [replaced the sound](#replacing-a-single-sound),
2. the sound from the chosen pack,
3. the sound from the fallback theme (Rich or Classic).

## Quick start

1. Make or find short sounds (up to 3 seconds each) that you are allowed to use.
2. Name each file after the sound it replaces, using the [sound names](#sound-names) below, for example `user_joined.ogg` and `user_left.ogg`.
3. Write a `manifest.json` (see [The manifest](#the-manifest)).
4. Put the manifest and the sound files into one zip file, with no folders inside (see [Building the zip](#building-the-zip)), and name it `my-pack.mcsounds`.
5. In Mumcord, open **Settings > Notifications**, click **Import sound pack** and pick your file (see [Testing your pack](#testing-your-pack)).

## The manifest

`manifest.json` describes the pack. It is a small JSON text file, saved as UTF-8.

```json
{
  "format": 1,
  "name": "Forest Morning",
  "author": "Alex",
  "version": "1.0",
  "description": "Birds and wooden knocks, quiet enough for long evenings."
}
```

| Field | Required | Rules |
|---|---|---|
| `format` | yes | A whole number. Use `1`. A pack with a higher number is refused as "made for a newer Mumcord". |
| `name` | yes | 1 to 40 characters. Shown in Settings. |
| `author` | yes | 1 to 40 characters. |
| `version` | yes | 1 to 20 characters, free text such as `1.0` or `2026-12`. |
| `description` | no | Up to 200 characters. |

Spaces at the start and end of a text are removed. Texts must not contain control characters (such as line breaks or tabs). Other fields are ignored, so you can add your own notes. The whole file may be at most 16 KB.

The pack's name also decides which pack it is: importing a pack with the same name as one you already imported replaces the old one. That makes it easy to try changes; see [Testing your pack](#testing-your-pack).

## Sound names

There are 29 sounds. The list follows the order of the events in **Settings > Notifications**. Some events have two sounds (for example a join and a leave sound).

| File name (without extension) | Event in Settings > Notifications |
|---|---|
| `message` | New message in your channel, a followed channel or a private chat |
| `mention` | Someone mentions you |
| `user_joined` | Someone joins or leaves your channel (join) |
| `user_left` | Someone joins or leaves your channel (leave) |
| `server_joined` | Someone connects to or leaves the server, or moves channel (connect) |
| `server_left` | Someone connects to or leaves the server, or moves channel (leave) |
| `voice_join` | You join a channel for voice |
| `channel_switch` | You switch to another channel while in voice |
| `mute` | You mute or unmute yourself (mute) |
| `unmute` | You mute or unmute yourself (unmute) |
| `deafen` | You deafen or undeafen yourself (deafen) |
| `undeafen` | You deafen or undeafen yourself (undeafen) |
| `hang_up` | You disconnect from a server |
| `quit` | You quit Mumcord while in a voice channel |
| `party_started` | Someone starts a watch party in your channel |
| `party_joined` | Someone joins your watch party |
| `party_left` | Someone leaves your watch party |
| `share_started` | Someone starts a screen share in your channel |
| `share_stopped` | A screen share in your channel ends |
| `viewer_started` | Someone starts watching your screen share |
| `viewer_stopped` | Someone stops watching your screen share |
| `camera_started` | Someone turns on their camera in your channel |
| `camera_stopped` | Someone turns off their camera in your channel |
| `own_camera_started` | You start sharing your camera |
| `own_camera_stopped` | You stop sharing your camera |
| `plugin_activity` | Someone starts a plugin activity |
| `plugin_event` | Plugin events |
| `kicked` | You are kicked from a server |
| `banned` | You are banned from a server |

Each sound may appear only once: `mention.ogg` and `mention.wav` in the same pack make it invalid. Files with a name that is not in this list are skipped with a note, so a pack made for a newer Mumcord with more sounds still works in this one.

## Audio rules

**File types:**

| Type | Extensions |
|---|---|
| Ogg/Opus | `.ogg`, `.opus` (Ogg files must use the Opus codec; Ogg Vorbis is not played) |
| WAV | `.wav` (normal PCM or float) |
| MP3 | `.mp3` |
| FLAC | `.flac` |

**Length and size:** each sound may be at most **3 seconds** long and each file at most **1 MB**. A sound that is longer or bigger is **left out, not cut short**: the import dialog says which one and why, and that event plays the fallback theme instead. Shorten the sound yourself and import the pack again.

**Channels and sample rate:** Mumcord plays every sound as mono at 48 kHz. Stereo files and other sample rates are converted on import, so they work, but mono 48 kHz files are exactly what you hear, with no surprises.

**Loudness:** notification sounds should not be louder than the built-in ones. Mumcord caps every sound at the loudness of the built-in themes. A louder sound is turned down to the cap when you import it, and the import dialog marks it **Made quieter** when it was lowered by more than 1 dB. Quieter sounds are left as they are. Overall loudness is set with **Notification volume** in Settings.

**Tips for good notification sounds:**

- Keep them short. Most built-in sounds are well under a second; only rare events (like being banned) are longer.
- Start the sound right away, without silence at the beginning, so it plays at the moment of the event.
- Make related sounds a family: arrivals and starts rise, departures and stops fall. Then people can tell a join from a leave without looking.
- Make the important ones stand out, mainly `mention`, `kicked` and `banned`.
- No speech: a voice saying "user joined" is easily confused with someone talking in the channel.

## What makes a pack invalid

Mumcord checks every pack before it installs anything. If one of these is true, the whole pack is refused, nothing is installed, and the import dialog lists the reasons:

- The file is not a zip file, or it is damaged.
- The file is larger than 40 MB or holds more than 100 entries.
- A file inside is encrypted (password-protected zip), is a link, or sits in a folder. Everything must be at the top level of the zip. (Folders named `__MACOSX` and hidden files starting with `.`, which macOS and some zip tools add on their own, are ignored.)
- `manifest.json` is missing, is not valid JSON, or a field breaks the rules above.
- The manifest's `format` is higher than this Mumcord understands.
- A file has a type Mumcord does not play (for example `.m4a` or `.txt`), or a sound file cannot be read.
- Two files are for the same sound.
- No usable sound is left.

These only cause a note, and the rest of the pack is installed:

- a sound is longer than 3 seconds or bigger than 1 MB (left out, the fallback plays),
- a sound was too loud (made quieter),
- a file has an unknown sound name (skipped).

## Building the zip

The sound files and `manifest.json` must be at the **top level** of the zip, not inside a folder. The most common mistake is zipping the folder instead of the files in it.

**Linux (and macOS Terminal):** in the folder with your files, run:

```sh
zip -j my-pack.mcsounds manifest.json *.ogg
```

`-j` stores only the file names, without folders. Use `*.wav`, `*.mp3` or `*.flac` instead of `*.ogg` (or several of them) to match your files.

**Windows:** open the folder with your files, select `manifest.json` and all sound files (not the folder itself), right-click and choose **Send to > Compressed (zipped) folder** (on Windows 11: **Compress to ZIP file**). Rename the new file to `my-pack.mcsounds`, or keep the `.zip` ending; Mumcord accepts both. If Windows hides file endings, turn on **View > File name extensions** first.

**macOS Finder:** select `manifest.json` and all sound files (not the folder), right-click and choose **Compress Items**. Rename `Archive.zip` to `my-pack.mcsounds`, or keep the `.zip` ending.

## Testing your pack

1. Open **Settings > Notifications**. The **Sounds** card shows the sound sources as cards: Lo-fi, Rich, Classic, Retro Arcade, Calm and your imported packs.
2. Click **Import sound pack** and pick your `.mcsounds` or `.zip` file.
3. Read the import dialog. It lists the sounds in the pack with their length and a ▶ preview, the sounds that will come from the fallback theme, and notes for sounds that were left out, made quieter or skipped. For an invalid pack it lists the reasons and says that nothing was installed.
4. Choose your pack in the Sounds card. While a pack is chosen, pick where the missing sounds come from: "Sounds that *your pack* doesn't have come from **Rich** or **Classic**".
5. Listen with the ▶ buttons. Each event row also says where its sound comes from, for example "From Forest Morning" or "From Rich · not in Forest Morning". The previews play at the notification volume, like the real sounds.

To try a change, edit your files, build the zip again and import it again. Because the pack's `name` is the same, the new version replaces the old one.

**Manage packs** lists your imported packs (preview, use, remove) and the built-in sources. Lo-fi, Retro Arcade and Calm are built in and cannot be removed. If you remove the pack you are using, Mumcord switches back to its fallback theme.

Mumcord keeps its own copy of every imported pack, so you can move or delete the original file afterwards.

## Replacing a single sound

You can give any event your own sound without building a pack:

1. In **Settings > Notifications**, open the **⋯** menu of an event row and choose **Replace sound**.
2. Pick an audio file. The same file types and limits apply as for packs (at most 3 seconds and 1 MB); a longer or bigger file is refused with a message.
3. The dialog shows the file's type, length, size and waveform. Preview it and, if needed, adjust the **volume trim** from −12 dB to +6 dB. The loudness cap still applies, so a trim cannot make a sound louder than the built-in sounds.

Mumcord copies the file, so the original can be moved later. The row then shows "Your file · *file name*" and a **Custom** mark. Your own sound is used for every sound of its event (for "Someone joins or leaves your channel" it plays for joins and leaves) and stays when you switch to another pack or theme.

To undo it, choose **Reset to** *source* in the row's **⋯** menu. **Manage packs** also has **Reset all** to remove every own sound at once.

## Sharing a pack

A pack is just a file: send it in a chat, put it on a website or attach it to a forum post. Whoever gets it imports it with **Import sound pack**.

Before you share:

- **Only use sounds you are allowed to share.** Don't include sounds from games, films, TV, other apps or music unless their licence allows it. Sounds you recorded or synthesized yourself are safest.
- **Say how others may use your sounds.** For example, put the licence in the `description` ("CC0, free to use") or in the text you post with the pack. If you use sounds from others, follow their licence and credit them where it asks you to.
- Give the pack a clear `name` and raise the `version` when you publish an update.

## The bundled packs: Lo-fi, Retro Arcade and Calm

Mumcord's own packs are made the same way as yours: each is a `.mcsounds` file with a `manifest.json` and one sound per name, for all 29 sounds. Unlike the Rich theme they use no recorded or third-party audio. A small Python script, [`assets/sounds/packs/generate.py`](https://github.com/Mumcord/mumcord/blob/main/assets/sounds/packs/generate.py), computes every sound from plain waveforms, so there is nothing to credit. All three packs are dedicated to the public domain (CC0 1.0), like the Classic sounds. Running `python3 generate.py` writes them again, byte for byte the same.

All three follow the same design rules:

- **Arrivals rise, departures fall:** joins and starts go up in pitch, leaves and stops go down. Mute and deafen step down, unmute and undeafen step up.
- **The important ones stand out:** the mention and the moderation sounds (kicked, banned) are clearly different from everything else.
- **No louder than the built-in themes:** every sound peaks at −18 dBFS, like Rich and Classic, and its loudest 100 ms stays below the cap of −22 dBFS. The script refuses to build a pack when a sound is too loud, so Mumcord never has to turn them down.

**Retro Arcade** sounds like an old game console: 8-bit square, pulse and triangle waves, NES-style noise and short arpeggios (quick runs of notes). The mention is a bright double "coin" pickup; kicked is a harsh noise hit with a falling buzz, and banned is three heavier falling hits ending low (about 1 second).

**Calm** is made for long sessions: soft sine, bell and marimba-like tones. Each tone is built from a few sine waves whose higher parts fade faster, like a struck bar or bell. Every note starts with a slow, rounded 25 ms attack, so there are no sharp clicks. It uses the same rising and falling logic as Retro Arcade, only gentler.

**Lo-fi**, the default for new installs, is in the style of lo-fi hip-hop: a warm electric piano for people and your voice, a soft muted guitar for mute, deafen and cameras, and a vibraphone for messages and watch parties. Short jazzy chords (sevenths and ninths) play as quick arpeggios through a gentle low-pass filter, with a little tape wobble and a very faint vinyl crackle far below the notes. Kicked and banned add a soft kick drum under a dark falling line; banned is longer and lower.

| Pack | Loudest 100 ms (median) | Average while audible (median) | Length |
|---|---|---|---|
| Retro Arcade | −31.1 to −25.6 dBFS (−27.9) | −32.0 to −26.3 dBFS (−29.1) | 0.14 to 1.04 s |
| Calm | −28.6 to −26.1 dBFS (−26.8) | −31.5 to −29.1 dBFS (−30.0) | 0.41 to 1.44 s |
| Lo-fi | −31.1 to −25.4 dBFS (−27.2) | −34.6 to −30.1 dBFS (−31.3) | 0.37 to 1.43 s |

If you make your own pack in a similar way, these numbers are a good target: sounds in this range sit well next to the built-in themes and are never turned down.

## Technical details

- **Container:** a standard zip file. Mumcord reads it without unpacking it to disk first. Entry paths may not contain `/`, `\`, `:` or `..`.
- **Limits:** pack file up to 40 MiB, up to 100 entries (skipped files included), `manifest.json` up to 16 KiB, each sound file up to 1 MiB and up to 3.0 seconds of audio. Decoding stops as soon as a sound passes the limits, so a small file cannot expand into a very long sound.
- **Decoding:** Ogg/Opus, WAV (PCM or float), MP3 and FLAC are decoded and mixed down to mono at 48 kHz.
- **Loudness cap:** peak at most −18 dBFS and the loudest 100 ms window at most −22 dBFS RMS. A louder sound is scaled down until it meets both; "Made quieter" is shown when the reduction is more than 1 dB.
- **Storage:** Mumcord stores each imported pack in its data folder under `sound-packs/<id>/` as the manifest plus one 16-bit 48 kHz mono WAV per sound. The id is made from the pack name (lowercase letters, digits and dashes). Own sounds are stored as `sound-packs/custom/<event>.wav`.
- **Settings:** the chosen pack, its fallback theme and your own sounds (event, original file name, trim) are part of the profile's sound settings.

The full rules are in the specification, [FR-1.27b](https://github.com/Mumcord/mumcord/blob/main/specs/01-foundation-specification.md).

See also [Notifications and Do Not Disturb](Notifications-and-Do-Not-Disturb) and [Features](Features#sounds).
