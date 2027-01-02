<p align="center"><img src="site/logo.svg" width="180" alt="Blazar logo: a black hole with two jets"></p>

<h1 align="center">Blazar</h1>

<p align="center">A free video and file downloader for Windows.<br>
<a href="https://batuhan6666.github.io/blazar/">Website</a>, <a href="README.tr.md">Türkçe</a></p>

![Blazar: the download list in front of its black hole](site/kapak.jpg)

> **[Download for Windows](https://github.com/batuhan6666/blazar/releases/latest/download/Blazar-Kurulum.exe)** (Windows 10 and 11). Early version, in active development. The installer is not signed, so Windows may show a SmartScreen warning.

## Roadmap

- [x] Black hole renderer shared by the website, the app and the installer
- [x] Website
- [x] Desktop app: link list, exact size and bitrate, aria2 downloads, tray
- [x] Watch videos without downloading them
- [x] Download only the selected parts of a video and join them without re-encoding
- [x] The channel name and video link are written to the file's description
- [x] Library: folders, colors, notes, source details, frame-accurate player, moving files while keeping their dates
- [x] Browser extension for YouTube, Twitch, Kick, HLS and DASH, installed from the app or the installer
- [x] Twitch and Kick clips, YouTube search by date range and inside subtitles, alerts when a private video goes public, channel notes
- [x] Telegram: upload, browse and watch, with original dates and hashes kept in a local database
- [x] Installer and uninstaller, no administrator rights needed
- [x] A second player in its own window, built on mpv
- [x] First release
- [x] New version notice and updating from the app
- [x] Download window: file name, folder, quality and checksum before a download starts
- [x] A separate list for links to download later, with folders, tags and a scheduler
- [x] Import links from TXT, Markdown, CSV, HTML and JSON files
- [x] Other files besides media, with Blazar's own multi-connection engine
- [x] Search on Twitch and Kick without an API key; official APIs with your own key
- [x] Search from one box: channels, game covers and titles, on three sites at once
- [x] Delete files from disk through the Recycle Bin
- [x] Themes and interface scale
- [x] Twitch and Kick streamer tracking, live recording
- [x] Thumbnail preview, quality selection while playing, dragging files out of the window
- [x] Videos that become private move to the watchlist and return when public
- [x] Site sign-ins, stored encrypted
- [x] Downloads started in the browser move to Blazar
- [x] Original video files downloaded directly, without repackaging

## How it is built

For videos, yt-dlp finds the media, aria2 downloads it and FFmpeg joins it. Other files are downloaded by Blazar itself. They are not bundled: the app downloads them from their official addresses on first run and verifies their SHA-256. [mpv](https://mpv.io), used for the separate player window, is optional and installed the same way.

## License

Blazar is free and closed source. You may use it; redistributing, selling or modifying it needs permission: [license](LICENSE). Versions up to 0.4.0 were released under AGPL-3.0-or-later. Parts that belong to others: [third-party licenses](LISANSLAR.txt). Icons: Solar, 480 Design, CC BY 4.0.

Download only what you have the right to download.
