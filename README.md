# TagWidget

A Telegram widget for your Mac desktop. It sits on your wallpaper and never covers your windows: look at the desktop, check your chats, reply, get back to work.

## Download

**[Get the latest release](https://github.com/stephankov/TagWidget/releases/latest)** (Apple Silicon Macs, macOS 12 or newer)

## Features

- Lives at wallpaper level, drag it with the mouse or hold ⌥ and drag
- QR login, with cloud password support
- Instant chat search, results update with every letter
- Posts with several photos and videos are shown as one album
- See whether your message was read and whether your voice message was listened to
- Light and dark theme
- Launch at login

## First launch

The app is not signed by Apple yet.

1. Unzip the archive and drag TagWidget into Applications.
2. Right-click the app, choose "Open", then click "Open" again.
3. If macOS says the file is damaged, run this in Terminal:
   ```
   xattr -cr /Applications/TagWidget.app
   ```
4. Log in with QR: on your phone open Telegram, Settings, Devices, Link Desktop Device.

## Privacy

Everything runs on your computer. Your messages and account data go nowhere except Telegram's own servers. The session key is stored only on your Mac, and "Log out" in the app menu deletes it. More details in the [privacy policy](https://stephankov.github.io/TagWidget/#privacy).

## Disclaimer

TagWidget is an independent project. It is not affiliated with or endorsed by Telegram.
