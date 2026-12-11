# Media Tools — downloads

Installers for **Media Tools**, a small app that prepares Spotify and YouTube music and video as local files for ProPresenter and other presentation or audio software. It runs on your own computer in its own window and is in Norwegian.

The chord-sheet tool (Tekster) is now its own app, **Media Tools Tekstimport**, with its own downloads: https://github.com/Markus344/tekstimport-releases

## Download

Open the [latest release](https://github.com/Markus344/media-tools-releases/releases/latest) and download the installer for your computer:

| Windows 10/11 (64-bit) | Mac with Apple Silicon (M1 or newer), macOS 15+ |
| --- | --- |
| `Media-Tools-Setup-<version>.exe` | `Media-Tools-Mac-Apple-Silicon-<version>.dmg` |

- **Windows:** run the installer, then open the app from the Start menu or the desktop.
- **Mac:** open the .dmg, drag the app to **Applications** (Programmer), then open it from there. The first start takes a few extra seconds while the app sets up its download engine.
- **Mac with macOS 14 (Sonoma):** since 3.2.5, Media Tools needs macOS 15 or newer, because its FFmpeg does. On macOS 14, keep using [3.2.4](https://github.com/Markus344/media-tools-releases/releases/tag/v3.2.4) and ignore the update banner.
- **Mac with an Intel processor:** version 3 does not run on Intel Macs. Keep using [2.8.0](https://github.com/Markus344/media-tools-releases/releases/tag/v2.8.0) (`Media-Tools-Mac-2.8.0.zip`).

For a while, releases here also carry Media Tools Tekstimport's installers (`Media-Tools-Tekstimport-…`), so that copies of Tekstimport from before 3.3.0 find their update. Media Tools itself is the two files above.

**Media Tools Nedlaster** (3.2 to 3.2.7) is no longer made: install Media Tools instead and remove Nedlaster. They share remembered songs, downloads and settings, so nothing is lost.

Each release also lists the SHA-256 checksums of its files in `SHA256SUMS.txt`.

## First launch

The installers are not signed yet, so the computer may warn you the first time:

- **Windows:** if SmartScreen says "Windows protected your PC", choose **More info**, then **Run anyway**.
- **Mac:** if macOS says the app cannot be opened, go to **System Settings → Privacy & Security** and choose **Open Anyway**.

Do not turn off your computer's security protections.

## Updates

The app tells you when a new version is published here. Download the new installer and run it (Windows), or drag the new app to Applications and replace the old one (Mac). Your settings, download history and downloaded media are kept. Updating from 2.x: the Spotify Client ID has to be pasted once more.

The download engine (yt-dlp) updates itself when the app opens. If YouTube downloads stop working, choose **Se etter oppdatering** under **Innstillinger → Nedlastingsmotor** in the app. If the app says a tool is missing, **Vis detaljer** in the same place shows what it answered.

## Please note

Only download recordings you own or have permission to use. Media Tools does not bypass paid access, DRM or account restrictions. It is independent of Spotify, YouTube and Renewed Vision (ProPresenter).

The source code is kept in a private repository.
