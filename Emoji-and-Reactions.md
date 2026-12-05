# Emoji and reactions

Since 0.12.0 Mumcord has an emoji picker in the message field and lets you react to chat messages with emoji, in channels and in private chats.

## Emoji picker

Click the **Emoji** button in the message field to open the picker.

![Emoji picker, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/emoji-picker-dark.png)
![Emoji picker, light](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/emoji-picker-light.png)

- **Search** in your own language; English names always work too.
- **Categories** and your **recently used** emoji.
- **Skin tone:** the tone you choose applies everywhere.

## Typing emoji with a colon

Type `:` and two letters, and Mumcord suggests matching emoji: `:thu` offers 👍. A full code such as `:thumbs_up:` or `:+1:` turns into its emoji right away.

![Emoji suggestions, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/emoji-suggestions-dark.png)
![Emoji suggestions, light](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/emoji-suggestions-light.png)

## Emoji look the same everywhere

Emoji in chat messages, reply headers, link preview titles and the private chat list are drawn with the bundled Noto emoji set. They look the same on Windows, macOS and Linux, also on Linux systems without a colour emoji font. Copying a message still gives you the normal emoji characters. People on the official Mumble client see the emoji as ordinary characters.

![Emoji in a message, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/emoji-message-dark.png)

## Reacting to a message

- Hover over a message (or focus it with the keyboard) and choose **React**, or press **+** on a focused message.
- A quick row shows your six most-used emoji. **More** opens the full picker.

![Quick reactions, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/reactions-quick-row-dark.png)
![Quick reactions, light](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/reactions-quick-row-light.png)

Reactions appear as small chips under the message. Click a chip to add your reaction or to take it back. Hover over or focus a chip to see who reacted; **View reactions** in the message's right-click menu lists everyone.

![Reaction chips, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/reactions-chips-dark.png)
![Reaction chips, light](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/reactions-chips-light.png)
![Who reacted, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/reactions-tooltip-dark.png)
![View reactions, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/reactions-dialog-dark.png)

## Good to know

- Other Mumcord users see your reaction within a second.
- **Private chats:** if your chat partner is offline, your reaction reaches them when they come back within 30 days.
- **People who were offline** get the reactions on channel messages through [history sync](Flow-History-Sync). A reaction that came from someone else's history names that person in its tooltip until the reactor's own Mumcord confirms it.
- Reactions **never notify** anyone.
- Reactions stay when a message is edited and disappear when it is deleted.
- Nobody can react in someone else's name.
- A message can have at most 20 different emoji, and each person can use up to 10 of them on one message.
- People on the official Mumble client or an older Mumcord do not see reactions.

![Reactions in a private chat, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/reactions-private-dark.png)
