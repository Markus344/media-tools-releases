# Media Tools — downloads

Installers for **Media Tools**, small apps that prepare Spotify and YouTube media as local files for ProPresenter and other presentation or audio software, and turn chord sheets into ProPresenter slide text. They run on your own computer in their own window and are in Norwegian.

## Download

Media Tools comes as three apps (since 3.2). Open the [latest release](https://github.com/Markus344/media-tools-releases/releases/latest) and download the one you need:

| App | What it does | Windows 10/11 (64-bit) | Mac with Apple Silicon (M1 or newer), macOS 15+ |
| --- | --- | --- | --- |
| **Media Tools** | Both of the two below | `Media-Tools-Setup-<version>.exe` | `Media-Tools-Mac-Apple-Silicon-<version>.dmg` |
| **Media Tools Nedlaster** | Music and video from Spotify and YouTube | `Media-Tools-Setup-Nedlaster-<version>.exe` | `Media-Tools-Nedlaster-Apple-Silicon-<version>.dmg` |
| **Media Tools Tekstimport** | Chord sheets to ProPresenter slide text; works offline | `Media-Tools-Tekstimport-Setup-<version>.exe` | `Media-Tools-Tekstimport-Apple-Silicon-<version>.dmg` |

- **Windows:** run the installer, then open the app from the Start menu or the desktop.
- **Mac:** open the .dmg, drag the app to **Applications** (Programmer), then open it from there. The first start of Media Tools and Media Tools Nedlaster takes a few extra seconds while the app sets up its download engine.
- **Mac with macOS 14 (Sonoma):** since 3.2.5, Media Tools and Media Tools Nedlaster need macOS 15 or newer, because their FFmpeg does. On macOS 14, keep using [3.2.4](https://github.com/Markus344/media-tools-releases/releases/tag/v3.2.4) and ignore the update banner. Media Tools Tekstimport still runs on macOS 14.
- **Mac with an Intel processor:** version 3 does not run on Intel Macs. Keep using [2.8.0](https://github.com/Markus344/media-tools-releases/releases/tag/v2.8.0) (`Media-Tools-Mac-2.8.0.zip`).

Media Tools and Media Tools Nedlaster share their downloads and remembered songs, so only one of them can be open at a time.

Each release also lists the SHA-256 checksums of its files in `SHA256SUMS.txt`.

## First launch

The installers are not signed yet, so the computer may warn you the first time:

- **Windows:** if SmartScreen says "Windows protected your PC", choose **More info**, then **Run anyway**.
- **Mac:** if macOS says the app cannot be opened, go to **System Settings → Privacy & Security** and choose **Open Anyway**.

Do not turn off your computer's security protections.

## Updates

Each app tells you when a new version of it is published here. Download the new installer and run it (Windows), or drag the new app to Applications and replace the old one (Mac). Your settings, download history and downloaded media are kept. Updating from 2.x: the Spotify Client ID has to be pasted once more.

The download engine (yt-dlp) updates itself when the app opens. If YouTube downloads stop working, choose **Se etter oppdatering** under **Innstillinger → Nedlastingsmotor** in the app. If the app says a tool is missing, **Vis detaljer** in the same place shows what it answered.

## Please note

Only download recordings you own or have permission to use. Media Tools does not bypass paid access, DRM or account restrictions. It is independent of Spotify, YouTube and Renewed Vision (ProPresenter).

The source code is kept in a private repository.
