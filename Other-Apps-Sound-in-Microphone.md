# Keeping other apps' sound out of your microphone (Beta)

With speakers instead of headphones, your microphone also hears the music, videos and games your computer plays, and the others hear them too. Echo cancellation alone only removes what Mumcord itself plays (the other people's voices). With **Also remove other apps' sound** switched on, Mumcord also removes the sound of other apps from your microphone.

The option is **off by default** and is a Beta feature. With headphones you do not need it.

## Turning it on

Open **Settings > Voice & Audio** and switch on **Also remove other apps' sound**, just below **Echo cancellation**. The line below the switch tells you whether it is working.

![Also remove other apps' sound, active, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/settings-voice-echo-reference-active-dark.png)
![Also remove other apps' sound, active, light](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/settings-voice-echo-reference-active-light.png)

## Where it works

| System | Other apps' sound | Since |
|---|---|---|
| Linux with PipeWire | Available, no prompt. Sound mixers show a recording stream called "Mumcord echo reference" while it runs. | 0.11.0 |
| Linux without PipeWire | Not available; the switch says "Needs PipeWire". | |
| Windows 10 and 11 | Available, no prompt. Windows reads back what the output device plays. | 0.12.0 |
| macOS 14.2 and newer | Available. macOS asks once for permission to "record system audio". | 0.12.0 |
| macOS 13 to 14.1 | Not available; the switch says "Needs macOS 14.2 or newer". | |
| FreeBSD | Not available. | |

## The macOS permission

The first time you switch the option on, Mumcord explains that macOS will ask to "record system audio", and then macOS asks once. Mumcord only uses this to subtract the sound from your microphone.

![macOS explanation, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/settings-voice-echo-reference-explanation-dark.png)

If macOS has not allowed it, the line below the switch says so and offers **Open System Settings**. Until you allow it, only Mumcord's own sound is removed, as before.

![macOS permission missing, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/settings-voice-echo-reference-permission-dark.png)

## Limits

- It needs **Echo cancellation** and does not work in low-latency mode.
- It only removes sound from the output device Mumcord plays to. Music on your speakers while Mumcord plays to a headset stays in the microphone.
- Expect "clearly quieter", not "always gone": loud music through small speakers distorts, and distortion cannot be subtracted completely.
- If the capture stops working, Mumcord quietly goes back to removing only its own sound and keeps trying.
- On macOS, an output device that is also a microphone (some USB headsets) cannot be used for this.

## Privacy

The captured sound is only used to subtract it from your microphone. It is never sent, recorded, stored or logged.

## Related

- [Lowering other apps while people talk](Lowering-Other-Apps): makes other apps quieter for you while someone talks.
- [Troubleshooting](Troubleshooting#other-apps-sound-still-in-the-microphone)
