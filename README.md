# Grabwell

Grabwell is a free Mac app that saves video, sound, images and files from web pages. Paste a link, choose what you want, and it lands in your Downloads folder.

![Grabwell's main window](docs/main.jpg)

## Download

**[Download Grabwell for Mac](https://github.com/perseus-sepahi/grabwell-app/releases/latest/download/Grabwell.dmg)** (free, about 2.8 MB)

Open the disk image and drag Grabwell into Applications. The app is signed with a Developer ID and notarized by Apple, so it opens without security warnings.

- A Mac with Apple silicon and macOS 14 Sonoma or newer. On an Intel Mac, use [Grabwell 1.2.0](https://github.com/perseus-sepahi/grabwell-app/releases/tag/v1.2.0), the last version that runs there.
- The Liquid Glass design appears on macOS 26 and newer

## What it does

- **Video.** Saves videos from more than 1,800 video and social media sites, in the quality you choose, as files that play in QuickTime. On other pages, Grabwell opens the page out of sight, finds the main video and saves that.
- **Audio.** Saves just the sound of any video, music or podcast link, as MP3, M4A, Opus, FLAC or WAV.
- **Images and files.** Opens the page, finds its images, sounds, videos, PDFs and other files, and lets you pick what to save. Images are saved at full size.
- **Built-in browser.** Press play on a page and Grabwell catches the real link while it plays. Sign in to a site once in this browser, and downloads from that site use your login.
- **Fast.** Fetches a video over several connections at once, and falls back to one where a site doesn't accept that.
- **Keeps working.** Sites change often. Grabwell updates its download engine by itself and retries with a newer one when a site stops working.
- **Stays up to date.** New versions of Grabwell install by themselves when you quit.
- **A real Mac app.** A download queue with progress, retry and resume, playlists, drag and drop, and notifications.

![Picking images and files from a page](docs/browser.jpg)

## First launch

There is nothing to set up. Grabwell uses three open-source tools: **yt-dlp** finds and downloads media, **ffmpeg** joins video and audio and converts sound, and **Deno** runs the player scripts some large video sites need. The first time it opens, Grabwell installs the ones your Mac doesn't have, up to about 155 MB, and checks each against its published checksum. Links you add meanwhile start when it's done. Working copies you already have, for example from Homebrew, are used instead.

To stop Grabwell installing tools at launch, use Settings › Tools. A download still fetches what it needs.

## Updates

From version 1.2.0, Grabwell updates itself. About once a day it looks for a new version, downloads it in the background and installs it when you quit, only if it carries Grabwell's own signature. Use Grabwell › Check for Updates… to check now, and Settings › General to turn automatic checks or installs off.

Versions 1.1.0 and earlier can't update themselves. Download the latest version once and replace the old copy.

## Privacy

Grabwell has no account, no analytics and no tracking. It connects only to:

- the pages you open;
- the official release pages of yt-dlp and Deno, and a standalone ffmpeg build server, when it installs or updates those tools;
- its own release page, about once a day, to look for a new version of Grabwell. This sends nothing about your Mac or your downloads, and you can turn it off in Settings › General.

Its notifications are shown locally by your Mac. Logins you make in its browser stay on your Mac. They are shared with the download engine only for the download you start, through a private file that is deleted afterwards.

## Please use it fairly

Save only what you own or have permission to keep. Some sites' terms don't allow downloading, and saved videos stay protected by copyright. Videos protected with DRM can't be saved by Grabwell or any other downloader.

## Support

Found a bug or a page that won't download? [Open an issue](https://github.com/perseus-sepahi/grabwell-app/issues) with the link and what you expected. The Copy Diagnostic Log item in a download's right-click menu helps.

## Licence

Grabwell is free to download and use. See [LICENSE.md](LICENSE.md) for the terms and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the open-source software it includes and works with.

Made by Perseus Sepahi. More at [perseus-sepahi.github.io/software/grabwell](https://perseus-sepahi.github.io/software/grabwell/).
