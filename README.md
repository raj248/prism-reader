<div align="center">

<!-- Optional: drop your icon at docs/icon.png and uncomment
<img src="docs/icon.png" width="96" alt="Prism Reader icon">
-->

# Prism Reader

**One reader for your EPUBs, web novels and webtoons.**
Read local files, follow new chapters from your own tracker server, and keep progress, bookmarks and notes in sync between your phone and your computer.

[![Latest release](https://img.shields.io/github/v/release/raj248/prism-reader?label=latest&style=flat-square)](https://github.com/raj248/prism-reader/releases/latest)
[![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](LICENSE)
![Platforms](https://img.shields.io/badge/platforms-Android%20%C2%B7%20Windows%20%C2%B7%20Linux-lightgrey?style=flat-square)

[**Download**](#download) · [**Features**](#features) · [**Getting started**](#getting-started) · [**FAQ**](#faq)

</div>

---

## Screenshots

<!--
  Replace the placeholder images in docs/screenshots/ with real ones, keeping the file names.
  Phone shots look best at about 1080x2340, desktop shots at about 1600x1000.
-->

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/screenshots/01-library.png" alt="Library"><br><sub><b>Library</b><br>Local files and tracked books in one place</sub></td>
    <td align="center" width="33%"><img src="docs/screenshots/02-reader.png" alt="Reader"><br><sub><b>Reader</b><br>Clean, distraction-free reading</sub></td>
    <td align="center" width="33%"><img src="docs/screenshots/03-reader-panel.png" alt="Reader panel"><br><sub><b>Reader panel</b><br>Chapters, settings, bookmarks and notes</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="docs/screenshots/04-reader-themes.png" alt="Reader themes"><br><sub><b>Reader themes</b><br>14 built in, plus your own</sub></td>
    <td align="center" width="33%"><img src="docs/screenshots/05-book-detail.png" alt="Book details"><br><sub><b>Book details</b><br>Chapters, downloads and server tools</sub></td>
    <td align="center" width="33%"><img src="docs/screenshots/06-settings.png" alt="Settings"><br><sub><b>Settings</b><br>App colours, sync and servers</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/07-desktop-library.png" alt="Desktop library" width="49%">
  <img src="docs/screenshots/08-desktop-reader.png" alt="Desktop reader" width="49%">
  <br><sub><b>On the desktop</b>: the same app on Windows and Linux</sub>
</p>

---

## Why Prism Reader?

Reading online fiction usually means a pile of tools: a browser extension to grab chapters, a file manager full of EPUBs, a separate reader app, and no easy way to carry your place from one device to the next.

Prism Reader puts that in one app:

- **Your books stay yours.** Local EPUBs are read straight from your device. Tracked books come from a server **you** run, not from a company's cloud.
- **You don't need a server to start.** Without one, it's a fast, good-looking EPUB reader. Add a tracker server later when you want new chapters, offline downloads and sync.
- **Your place follows you.** Progress, bookmarks, highlights and notes sync between your devices, and the app asks before it jumps you to a further position.
- **It's comfortable to read in.** Many themes, your own fonts and colours, and per-book settings.
- **It's open.** Free software under the GPL-3.0.

---

## Download

Get the latest build from the **[Releases page](https://github.com/raj248/prism-reader/releases/latest)**.

| Platform | File | Notes |
| --- | --- | --- |
| **Android** | `Prism-Reader-<version>-android.apk` | Android 7.0 or newer. Allow installs from your browser or file manager when asked. |
| **Windows** | `Prism-Reader-<version>-windows.msi` | Double-click to install. |
| **Linux** | `Prism-Reader-<version>-linux.deb` | `sudo apt install ./Prism-Reader-<version>-linux.deb` |

Every release also has a `SHA256SUMS.txt` so you can check your download:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

After you've installed it, the app checks this repository for newer releases and shows what changed once after each update (also under **Settings, About**).

---

## Features

### Reading
- EPUB reader with a floating panel for **chapters, reading settings and book details**.
- **Bookmarks, highlights and notes** with a Bookmarks panel to jump back to them.
- **14 built-in reader themes** (Light, Sepia, Dark, Black, Grey, Sage, Solarized, Gruvbox, Nord, Dracula, Midnight, Night amber) and **custom themes**: pick background, text and link colours with a live preview and a contrast warning.
- Quick **light/dark switch** in the reader that remembers your last light and dark theme.
- Adjustable typography, including **your own fonts**.
- **Per-book settings**: change the look for one book or for every book.
- Picks up exactly where you stopped, and can **reopen your last book straight in the reader** when the app starts.

### Library
- Finds EPUBs in the **folders you choose** on your device, quickly, and adds new ones in batches while it scans.
- **Open an EPUB from your file manager**, a download or a mail attachment (Android).
- **Categories**, search and sorting, plus automatic filter chips: **Local only**, **Downloaded** and **Shelf**.
- **Hidden library** for books you'd rather not see in the main list.
- Light novels live on a **shelf**: whole EPUB files you can upload to your server and download on another device.

### Tracker servers (optional)
- Follow **web novels and webtoons** and get new chapters as they appear.
- **Download chapters** for offline reading, with optional auto-update for the books you pick.
- Add a book by **sharing a link** from your browser to the app. If you're offline, it waits in an outbox and is sent later.
- Use **several servers side by side**, and join a server someone shared with you as a **guest**.
- **Missing images?** Chapters show how many images failed, and *Fix missing images* asks the server to fetch them again.
- Manage a book from the app: pause, check now, server cache, per-book settings, and more.
- **Server logs screen** to see what your server is up to without leaving the app.

### Sync
- **Reading progress** per device, with a prompt when another device is further ahead.
- **Bookmarks and notes** follow you from phone to desktop.
- **Background sync** keeps the library and new chapters up to date without opening the app.
- **Sync now** button and pull-to-refresh when you want it immediately.

### Looks
- Light, dark or system theme, with **true-black** mode for OLED screens.
- **10 colour palettes**, and **wallpaper colours** on Android 12 and newer.

### Privacy and sharing
- Your library lives on your device and on servers you choose.
- **Guest access**: give someone their own named token that you can revoke. Guests see public books and the ones they add, and their reading progress is visible only to them and to you. They never see logs, devices, tokens or backups.

---

## Getting started

### 1. Install
Download the file for your system from the [Releases page](https://github.com/raj248/prism-reader/releases/latest) and install it (see [Download](#download)).

### 2. Read your own EPUBs
1. Open **Settings, Library** and add the folders that hold your books. On Android the app asks for access to your files the first time.
2. Go back to the library. Your books appear as they're found.
3. Tap one to read. On Android you can also open an `.epub` from any file manager and choose Prism Reader.

### 3. Connect a tracker server (optional)
1. Open **Settings, Servers** and choose **Add a server**.
2. Enter the server's address and your token. If you were invited to someone else's server, use the guest token they gave you.
3. Pull down in the library (or press **Sync now** in **Settings, Sync**) to bring in your books.
4. To track a new book, share its page link to Prism Reader from your browser, or use the add button in the library.

### 4. Make it yours
- In the reader, open the panel, then **Settings**: pick a theme, a font and sizes. Use **New theme** to design your own.
- In **Settings, General**, choose a colour palette, light or dark, and true black.
- In **Settings, Sync**, choose whether the app syncs when it opens and in the background.

---

## FAQ

**Do I need a server?**
No. Reading local EPUBs, themes, bookmarks and notes all work without one. A tracker server adds new-chapter tracking, offline downloads, the shelf, and syncing between devices.

**What is a tracker server?**
A small program you run yourself (at home, on a VPS, or a NAS) that follows the sites you add, stores the chapters, and serves them to the app. Which sites work depends on the parsers your server has.
<!-- Add a link to the server's setup guide here once it is public. -->

**Can I sync between phone and computer without a server?**
Progress, bookmarks and notes sync through a tracker server. Without one, each device keeps its own.

**Will the same EPUB share progress across devices?**
Yes, if the files are identical. Prism Reader recognises a book by its contents, not its file name or folder.

**Does it work offline?**
Yes, for local EPUBs and for chapters you've downloaded. Anything you change offline is sent when you're back online.

**What happens if two devices disagree about where I am?**
Each device records its own position. When another device is further ahead, the app asks whether to continue from there; it never jumps without asking.

**Can I share my server with a friend?**
Yes. Create a guest token for them (and revoke it any time). They get their own reading progress, and they can add books that other guests can see.

**Is "hidden" the same as private?**
No. Hiding a book only moves it to the hidden library on your devices; it isn't security. Whether guests can see a book is a separate setting (public or not).

**Some chapters show placeholder images. Can I fix that?**
Open the book and choose **Fix missing images**. The server downloads the failed images again and the repaired chapters arrive on the next sync. Server raj248s can do it for every book from the library menu.

**Why does Android ask for "all files access"?**
Only to scan the folders you chose for EPUBs. If you just open files from your file manager, no extra access is needed.

**Which platforms are supported?**
Android 7.0 and newer, Windows (`.msi`) and Linux (`.deb`). There isn't a build for macOS or iOS at the moment.

**How do I update?**
Install the new release over the old one. The app also tells you when a newer release is available.

**Is it free?**
Yes. Prism Reader is free software under the [GPL-3.0](LICENSE).

**I found a bug or have an idea.**
Please [open an issue](https://github.com/raj248/prism-reader/issues). Which version you're on (Settings, About) and what you were doing help a lot.

---

## License

Released under the [GNU General Public License v3.0](LICENSE).
