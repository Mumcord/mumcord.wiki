# Lowering other apps while people talk

Since 0.12.0 Mumcord can make music, games, browsers and other programs quieter while someone in your voice channel talks, and bring them back smoothly afterwards. The official Mumble client calls this "attenuate other applications". It is **off by default**.

![Other applications card, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/28-other-apps-settings-dark.png)
![Other applications card, light](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/28-other-apps-settings-light.png)

## Turning it on

Open **Settings > Voice & Audio** and find the card **Other applications**:

- **Lower other apps while people talk:** the main switch.
- **Lowered volume:** how loud the other apps stay while people talk. 30 % by default.
- **Also lower them while I talk:** off by default. Your own voice then lowers other apps too, as in a phone call.
- **Never lower these apps:** games or players that should always keep their volume. **Manage…** shows the apps that make sound right now, so you can pick them from the list, or you can type a name.

![Never lower these apps, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/28-other-apps-exclusions-dark.png)
![Never lower these apps, light](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/28-other-apps-exclusions-light.png)

## What counts as "people talking"

- Only people in your own voice channel. Channels you only [listen to](Listening-to-Channels) do not count.
- People you muted do not count.
- While you are deafened, nothing is lowered.

## What Mumcord changes, and what it leaves alone

- Mumcord only changes the volume per app that your system's volume mixer shows. It never changes its own sound, your microphone or the master volume.
- If you change an app's volume yourself while it is lowered, Mumcord leaves that app alone.
- Volumes come back when you leave the channel or close Mumcord. If Mumcord crashes, it restores them at the next start, also for an app that was closed while it was lowered.

## Where it works

| System | Lowering other apps |
|---|---|
| Linux with PipeWire or PulseAudio | Available. Apps that use another sound system cannot be lowered. |
| Windows 10 and 11 | Available for apps that play through Windows. Apps in exclusive mode cannot be lowered. |
| macOS | Not available: macOS does not let one app change another app's volume. Lower the other app yourself, or use push-to-talk. |
| FreeBSD | Not available yet. |

Where it is not available, the card says **Not available** and why.

![Not available, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/28-other-apps-unavailable-dark.png)
![Not available, light](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/28-other-apps-unavailable-light.png)

## Related

- [Keeping other apps' sound out of your microphone](Other-Apps-Sound-in-Microphone): a different feature. It does not make other apps quieter for you; it stops your microphone from sending their sound to the others.
- **Video sound:** watch party and screen share sound has its own "Lower video sound while people talk" switch in the same settings page.
