# Notifications and Do Not Disturb

## Notification centre

A bell with an unread badge in the chat header (or **Ctrl+Shift+N**, **Cmd+Shift+N** on macOS) opens one list of everything that wants your attention on all connected servers, newest first: mentions (including `@all` / `@channel`), replies to your messages, chat and message requests with Accept and Decline right in the list, invites (a watch party or screen share starting in your channel, message cards or themes sent to you), update notices and servers that became unreachable. Filter by Mentions, Requests or Invites, dismiss single entries or use "Mark all as read". Entries live only while Mumcord runs. During Do Not Disturb the centre and badge keep collecting while sounds and toasts stay silent.

![Notification centre, dark](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/notification-centre-dark.png)
![Notification centre, light](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/notification-centre-light.png)

Your own messages never play a mention sound or show a notification.

## Clicking a notification

Since 0.12.0, clicking a system notification for a new message opens that message. Mumcord comes to the front, also when it is minimised, in the tray or behind other windows, and shows the channel chat the message was written in, or the private chat with that person, scrolled to the message and highlighted. If the message was deleted in the meantime, the chat opens without the jump; if the channel no longer exists, Mumcord only comes to the front. This works on Linux, Windows and macOS.

## Do Not Disturb

One switch silences notification sounds (message, mention, watch party and screen share) and in-app or system notifications on **all servers at once**. Voice keeps working, and your own join, leave and mute sounds still play. You find the switch in quick settings, in **Settings > Chat & Notifications** and in the tray menu. While the desktop's own Do Not Disturb is on, Mumcord shows "Do Not Disturb (system)".

![Do Not Disturb in quick settings](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/dnd-quick-settings-dark.png)
![Do Not Disturb in settings](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/dnd-settings-dark.png)

## Tray menu

The tray menu (menu bar menu on macOS) shows every connected server with its state and channel, plus Mute, Deafen, Do Not Disturb and a voice-server switcher.

![Tray menu](https://raw.githubusercontent.com/Mumcord/mumcord/main/docs/images/screenshots/tray-menu-dark.png)

## Kick and ban sounds

Being kicked or banned plays a sound. Each has its own switch in **Settings > Voice & Audio > Sounds** (both on by default) and follows the chosen sound theme.

## Sound packs

Since 0.14.0 notification sounds can also come from a sound pack, and any single sound can be replaced with your own file, in **Settings > Notifications**. How to make, test and share a pack: [Creating sound packs](Creating-Sound-Packs).

## Private messages overview

The **Messages** button at the top of the server bar lists every private conversation from every connected server, pinned first, then the newest, with unread counts. See [Blocking and private messages](Blocking-and-Private-Messages).
