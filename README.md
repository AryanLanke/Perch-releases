# Perch: downloads

**Perch is a quiet voice companion for Windows that works offline.** Hold a key and talk: your words are typed into whatever app is in front. Hold another key and ask: Perch opens apps and files, sets reminders, plays music, writes code and answers out loud. You can also circle something on screen and ask about it, right-click a file and ask to have it summarized, or ask for a daily briefing. Everything that listens and thinks runs on your PC.

This page is only for downloading Perch. There is one file to get.

## Install

1. **Download [Perch-Setup.exe](https://github.com/AryanLanke/Perch-releases/releases/latest/download/Perch-Setup.exe).** It is small. It is the only file you need.
2. **Run it.** Setup recommends a speech recogniser and an AI model for your PC, and you can tick any models you like (or none) and pick the folder or disk to install to. It shows how much it will download for your choices. The download is about 6.5 GB with the 4B model on an NVIDIA graphics card, and about 3 GB with the 1.5B model on a PC without one. No administrator rights are needed.
3. **Click Install Perch.** Setup downloads the rest of Perch by itself, checks every file and unpacks it. If your connection drops it carries on from where it stopped, so you can close the window and run Setup again later.
4. **Click Open Perch** when it says Perch is ready. Perch lives in the tray and starts when you sign in.

**You need:** Windows 11 (64-bit), a microphone, an internet connection for the install only, and free disk space for the models you pick (3 to 12 GB). After the install Perch works offline.

> **This early preview is not code-signed yet.** Windows SmartScreen may warn about `Perch-Setup.exe` (choose *More info*, then *Run anyway*), and Windows 11 with Smart App Control turned on will block it. A signed build comes before 0.1.0 is final.

To check the download, compare its SHA-256 with `Perch-Setup.exe.sha256` on the [release page](https://github.com/AryanLanke/Perch-releases/releases/latest). The other files listed there (`perch-*.zip`, `manifest.json`) are what Setup downloads for you; you don't need them.

## Uninstall

Open **Settings, Apps, Installed apps**, find **Perch** and choose **Uninstall**. Your settings and data are kept unless you tick *Also delete my settings*.

## Licence

Perch is free software under the GPL-3.0-or-later licence.
