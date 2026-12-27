<img width="240" height="240" alt="sideStash logo" src="images/logo.png" />

# sideStash

### Fold back the desktop. Find your stuff.

Developed by **DorfWorks**

**100% free. No ads, no accounts, no tracking, no data collection.**

## About

sideStash is a Windows app that keeps your desktop clear. Tuck apps, files and folders away under the corner of your screen. Click the yellow paper clip and the desktop folds back to show them.

<img width="420" alt="The desktop folded back to show stashed files and apps" src="images/screenshot.png" />

## Core Features

- **Move to sideStash** in the right-click menu of desktop icons
- Open it by clicking a paper clip, or just by hovering
- Secret spot: no paper clip, and it only opens when you hold a key you choose, such as Ctrl, and click
- Choose any corners or sides of the screen
- Right-click inside the stash to add an app, note, folder, or a shortcut to a file, folder or website
- Drag items in, out, or into a new order
- Delete items to the Recycle Bin
- Closes by itself when your mouse leaves
- Set how fast it folds, with a preview
- Private stash: ask for a password to open the stash and its settings
- Choose how long to hover before it opens
- Fits any resolution, scaling or screen shape, on every display
- Update check at launch
- Light and dark themes that can match Windows

## How It Works

1. Right-click a desktop icon and choose **Move to sideStash**, or drag it onto the paper clip.
2. Click the paper clip in the top-right corner of your desktop to open the fold.
3. Click an item to open it. To put it back on the desktop, drag it out, or right-click it and choose **Move back to desktop**.

To change where and how it opens, double-click the sideStash icon in the system tray.

<img width="480" alt="The sideStash settings window" src="images/settings.png" />

## Project Details

- **Developer:** DorfWorks LLC
- **Price:** 100% free
- **Latest version:** [see Releases](https://github.com/DorfWorks/sideStash/releases/latest)
- **Platform:** Windows
- **Type:** desktop app that runs in the system tray

## Requirements

| Windows version | Supported? |
|---|---|
| Windows 11 (64-bit, Intel or AMD) | Yes |
| Windows 11 on ARM | Should work, not tested yet |
| Windows 10 version 21H2 or later (64-bit, Intel or AMD) | Should work, not tested yet |
| Windows 10 32-bit or ARM | No |

If you try it on a version that hasn't been tested, please share how it went in the Issues section.

## Privacy

sideStash does not collect any data and does not call home. Your files, settings and password stay on your PC.

It only goes online to check GitHub for a newer version at launch, and you can turn that off in the app.

## Downloads

1. Download `sideStash-Setup.exe` from the [Releases](https://github.com/DorfWorks/sideStash/releases) section.
2. Run it and follow the steps. It installs just for you, so no administrator rights are needed.

To update, run the newer installer. Your settings and stashed items are kept. To remove it, use Settings > Apps > Installed apps.

### Security Warnings

sideStash is not code signed, because signing certificates are expensive. Windows or your antivirus may show a warning, or flag the file as a false positive, when you download or first run it.

If you're worried, you can check the file yourself before running it:

- [Jotti's malware scan](https://virusscan.jotti.org/)
- [VirusTotal](https://www.virustotal.com/gui/home/upload)

Only download sideStash from this repository's [Releases](https://github.com/DorfWorks/sideStash/releases) section.

## Good to Know

- **Your files are really moved.** They are kept in a normal folder called `sideStash` in your user folder.
- **A private stash keeps casual snoopers out, but it is not encryption.** While it is locked, the folder can't be opened in File Explorer either. Someone who knows Windows well and uses your account could still get around it, so don't rely on it for highly sensitive files.
- **A forgotten password can't be recovered.** Your files stay where they are.
- **Uninstalling never deletes your files.** You can have them put back on the desktop.
- **Windows 11** puts added menu items under **Show more options**. sideStash has a setting for the classic menu, which shows them right away.
- **Icons shared by every user** of the PC need administrator permission to move.
- **This PC and the Recycle Bin** can't be moved, because they aren't files.

## Support

Use the Issues section to report bugs, request features, or provide feedback.

---

Copyright © 2027 DorfWorks LLC. All rights reserved.

**Built from curiosity. Driven by code.**
