# You a Player
**Free audio player for your music files and YouTube, by SpotLight Software**

> ⚠️ **Alpha version (v0.0.18)** – early development. Features are still being added and changed, so expect bugs. Your feedback helps a lot!

![You a Player](You-a-Player.png)

You a Player is a portable Windows player where your own music files and YouTube links live in the same playlist. Main and Cue can use different outputs, so you can pre-listen to the next song in your headphones while the main song plays, like a DJ.

---

## What's new in v0.0.18
- **Mic rack presets** – current preset name, ‹ › to switch, Save and Save as…, Rename / Duplicate / Delete
- **Window behaves like a normal Windows window** – minimize from the taskbar, Win+D / Win+M, restore to the same state
- **Collapse to bar** – the bar stays where it is and opens only with the Expand button
- The experimental microphone is always off when the program starts

See the [release notes](../../releases/latest) for details.

---

## Features

### Playlist
- **Files and YouTube links in the same playlist** (Ctrl+V or "Paste YouTube link")
- **Icons in the playlist** – cover art from the file's tag, video thumbnail for YouTube
- **Multiple playlists in tabs** – drag tabs left and right, merge playlists
- **Crossfade** – one song fades out while the next fades in
- **Preload** – the next song is buffered ahead for smooth transitions
- **Start and end points** – remembered for every song, even after it is removed from a playlist
- **Drag and drop into the playlist** (from the Library, YouTube results or Explorer) – a small menu asks "to the bottom" or "where the mouse is" (option in Settings)
- **Playlists saved as .m3u8** – open them in VLC, Winamp or foobar2000 too
- **Grouping** by folder, artist, album, year or genre
- **Copy a playlist to a folder** – all its audio files in one place
- **5-star rating** – rate songs in the playlist and Library; the rating is saved into the file when the song ends
- **Play count** – shown next to the song duration
- **Sorting** – by rating, name, artist, duration, play count, BPM and more
- **BPM** – detected for your music files and shown as whole numbers; search with `bpm`, `120bpm` or `bpm 120-128` (experimental, Settings DEV)
- **Watched folder** – right-click a playlist tab to keep one folder scanned; only new audio files are added

### Library
- **Library button** – expand or collapse the right side
- **Up to 5 music folders** (folder squares with + and −)
- **Search while typing** through all your folders – **Local** or **Local + YouTube** (experimental)
- **YouTube sign-in** in its own window, with a lamp (green: signed in, grey: not signed in)

### Now playing
- **Your music files** – MP3, WAV, FLAC, OGG, AIFF, WMA
- **Cover art** from the file, square or round, or as a **CD** or **vinyl** with a tonearm
- **YouTube video** shown in the cover art frame
- **Tape stop** – click the cover art and the song slows down to a stop like a turntable; the next click speeds it up again (options in Settings)
- **Tag editor** – edit the song info in your files
- **Volume normalization** – ReplayGain or measured loudness (LUFS)

### DJ / Preview Cue
- **Main** and **Cue** each use their own output:
  - two outputs of the same sound card, e.g. rear speakers on the motherboard and front-panel headphones
  - two sound cards or audio interfaces
  - different channels of one audio interface (e.g. 1-2 and 3-4), if Windows shows them
- Pre-listen to another song in your headphones while the main song plays, with start and end points
- If both use the same output, You a Player works as one simple player

### General
- Custom colours and background pictures
- System tray (middle-click the tray icon: Play / Pause)
- Remembers the window size
- **Listening history** – sortable list with search, automatic clean-up and PDF export (Settings → History)
- **Collapse to bar** – the window shrinks to a thin bar and opens again with the Expand button
- Middle-click any control to reset it to its default value
- Built-in update (About → Check for update)
- **Settings DEV** – advanced options for testing, including the rating and play count options and an **experimental microphone** with its own effects rack (**Mic rack**: boxes like Gate, EQ, Compressor, Reverb, Delay, Limiter and Music duck connected with wires, with presets, Import / Export and Undo / Redo). With the experimental microphone off, the microphone is clean (only gain and Live/Mute). The experimental microphone is always off when the program starts – *experimental*

---

## Download

👉 **[Download the latest version](../../releases/latest)**

1. Open the **Releases** page and download `YouAPlayer.zip`.
2. Unzip the file.

The zip contains:
- `You a Player.exe` – the program
- `README.txt` – this information
- `EULA.txt` – license terms

**Download You a Player only from the official GitHub page:**
https://github.com/spotlight-software/You-a-player/releases
Copies from other websites may be changed or unsafe.

---

## Installation (Windows)

You a Player is **portable** – no installation needed. Copy `You a Player.exe` to any folder and start it.

SpotLight Software recommends:
```
Documents\SpotLight Software\Programs
```

**Antivirus check on first start:** when you start a new version for the first time, your antivirus or Windows SmartScreen may check the program before it opens. This can take a few seconds up to a minute, and nothing seems to happen meanwhile. Please wait and start the program only once, otherwise several copies may open after the check. You a Player was tested with **Avast Free Antivirus**.

If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**.

---

## Requirements

- Windows 10 / 11 (64-bit)
- Internet connection for YouTube
- Microsoft Edge WebView2 Runtime (already included in Windows 11 and most Windows 10 PCs)

---

## Files and folders

You a Player saves everything in your Documents folder:
```
Documents\SpotLight Software\
```
- `Settings\youaplayer.sett` – settings for this program
- `Settings\yourglobal.sett` – shared settings for all SpotLight Software programs and plugins (colour favourites)
- `Data\You a Player\` – playlists, Library, start and end points, thumbnails, history and your YouTube sign-in

New versions read your settings from there, so you keep them after updating.

---

## Privacy

You a Player **does not collect or send any personal data** to SpotLight Software.

- No tracking, no analytics, no ads from SpotLight Software.
- No registration, account or email address needed.
- No strings attached. You don't have to follow any social media accounts or sign up for anything to download and use the program. Free means free!
- **YouTube sign-in** happens on YouTube's / Google's own sign-in page. You a Player never sees your password. The sign-in (cookies) is stored only on your computer, in `Documents\SpotLight Software\Data\You a Player\WebView2\`.
- Playlists, Library, history and data usage are stored only on your computer.
- The program connects to the internet only:
  - to **YouTube**, when you use YouTube links, search or sign-in
  - to **GitHub**, when you click **Check for update** (in the About window). No data about you or your computer is sent.
  - when you click **Update**: the built-in SLS Updater downloads the new version from GitHub, checks it, and replaces the old version in the same folder.
  - when you click a link in the About window (GitHub, Issues, Donate): it opens in your web browser.

When you use YouTube, GitHub or PayPal, their own privacy policies apply.

---

## YouTube – important notice

You a Player is **not affiliated with, endorsed by or sponsored by YouTube or Google**, and there is **no agreement with Google**. YouTube is a trademark of Google LLC.

- The **YouTube sign-in and YouTube features are experimental.** You a Player only opens YouTube's own website.
- You a Player does **not block, skip or hide YouTube ads** in any way, and is not meant to.
- For playback without ads, we recommend **YouTube Premium**.
- You are responsible for following the YouTube Terms of Service and copyright rules, for example when you play music in a live stream or in public.
- **The YouTube option may be changed or removed in future versions** of You a Player, for example if YouTube changes its website or if legal issues arise.

---

## Bugs and ideas

Found a bug or have an idea? Open an **[Issue](../../issues)**.
Please include your Windows version, the You a Player version, and the steps that cause the problem.

---

## Support the project

You a Player is free. It is developed by one person in their free time. If the program helps you, every donation, big or small, means a lot. It helps me spend more time on new features, bug fixes and new programs.

☕ **[Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=CWFYMWSACFHBN)**

Thank you to everyone who supports the project! ❤️

---

## License

You a Player is **freeware**: free to use and free to share (original, unmodified, with the EULA). You may **not** sell, modify or repack it. See [EULA.md](EULA.md) for the full terms.

© 2026 SpotLight Software. All rights reserved.
