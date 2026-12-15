---
title: FOSS Alternatives
description: Free and open source replacements for common proprietary software, from office suites to password managers.
sidebar:
  order: 4
---

You do not have to switch to Linux to start using FOSS. Most of the programs below also run on Windows and macOS, so you can try them first on the system you already have. This page lists well-established, actively maintained projects that replace common proprietary software.

:::tip[Switch one app at a time]
Changing everything at once is stressful. Pick one app, use it for a few weeks, then move to the next. Keep the old app around until you are sure the new one does what you need.
:::

## Everyday software

| Category | Proprietary | FOSS alternative | Notes |
| --- | --- | --- | --- |
| Operating system | Windows, macOS | Linux distributions (Ubuntu, Fedora, Linux Mint, Debian) | See the [Linux section](/linux/) |
| Office suite | Microsoft Office | [LibreOffice](https://www.libreoffice.org/) | Opens and saves `.docx`, `.xlsx` and `.pptx`. Complex layouts may shift slightly. |
| Web browser | Chrome, Edge | [Firefox](https://www.mozilla.org/firefox/) | Chromium is the open source base of Chrome |
| Email client | Outlook | [Thunderbird](https://www.thunderbird.net/) | Also handles calendars and contacts |
| Password manager | LastPass, 1Password | [KeePassXC](https://keepassxc.org/), [Bitwarden](https://bitwarden.com/) | KeePassXC stores an encrypted file locally; Bitwarden syncs through a server |
| Notes | Evernote, OneNote | [Joplin](https://joplinapp.org/) | Markdown notes with optional end-to-end encrypted sync |
| PDF reader | Adobe Acrobat Reader | Okular (KDE), Document Viewer (GNOME) | Usually preinstalled on Linux desktops |
| Media player | Windows Media Player, QuickTime | [VLC](https://www.videolan.org/vlc/), mpv | VLC plays almost any format |
| File archiver | WinRAR | [7-Zip](https://www.7-zip.org/) (Windows), Ark (KDE), File Roller (GNOME) | |
| Torrent client | uTorrent | [qBittorrent](https://www.qbittorrent.org/), Transmission | No ads |
| Two-factor (2FA) app | Google Authenticator, Authy | Aegis (Android), [Ente Auth](https://ente.io/auth/) | Back up your 2FA codes |
| Android app store | Google Play | [F-Droid](https://f-droid.org/) | Only lists FOSS apps |

## Creative software

| Category | Proprietary | FOSS alternative | Notes |
| --- | --- | --- | --- |
| Photo editing | Adobe Photoshop | [GIMP](https://www.gimp.org/) | Different interface; expect a learning period |
| Digital painting | Photoshop, Clip Studio Paint | [Krita](https://krita.org/) | Made for artists and drawing tablets |
| Vector graphics | Adobe Illustrator | [Inkscape](https://inkscape.org/) | Uses SVG as its native format |
| Video editing | Adobe Premiere, Final Cut Pro | [Kdenlive](https://kdenlive.org/), [Shotcut](https://shotcut.org/) | Both are good for beginners and hobby projects |
| 3D modelling and animation | Maya, 3ds Max | [Blender](https://www.blender.org/) | Used in professional studios; also does video editing and compositing |
| Audio editing | Adobe Audition | [Audacity](https://www.audacityteam.org/) | Great for podcasts and simple recordings |
| Music production (DAW) | Pro Tools, Logic Pro | [Ardour](https://ardour.org/), LMMS | |
| Screen recording and streaming | Various paid tools | [OBS Studio](https://obsproject.com/) | The standard tool for streamers |
| Diagrams | Microsoft Visio | [draw.io](https://www.drawio.com/) | Runs in the browser or as a desktop app |

## Communication and cloud

| Category | Proprietary | FOSS alternative | Notes |
| --- | --- | --- | --- |
| Messaging | WhatsApp, Facebook Messenger | [Signal](https://signal.org/) | End-to-end encrypted by default; needs a phone number to register |
| Group chat | Discord, Slack | [Element](https://element.io/) (Matrix) | Matrix is a decentralised chat network; you can join from any server |
| Video calls | Zoom, Google Meet | [Jitsi Meet](https://jitsi.org/) | Works in the browser with no account |
| Cloud storage | Dropbox, Google Drive | [Nextcloud](https://nextcloud.com/) | Self-hosted or from a provider; see [Starter Services](/self-hosting/starter-services/) |
| File sync between devices | Dropbox, OneDrive | [Syncthing](https://syncthing.net/) | Syncs directly between your devices, no cloud |
| Photo backup | Google Photos, iCloud Photos | [Immich](https://immich.app/) | Self-hosted |
| Maps and navigation | Google Maps | [OsmAnd](https://osmand.net/), [OpenStreetMap](https://www.openstreetmap.org/) | OsmAnd works offline using OpenStreetMap data |

## Developer tools

| Category | Proprietary | FOSS alternative | Notes |
| --- | --- | --- | --- |
| Code editor | Visual Studio Code (Microsoft build) | [VSCodium](https://vscodium.com/), Neovim, Kate | See [Text Editors](/dev-tools/text-editors/) |
| Code hosting | GitHub | [Forgejo](https://forgejo.org/) / [Gitea](https://about.gitea.com/), [Codeberg](https://codeberg.org/) | Codeberg is a non-profit service running Forgejo |

## Things to keep in mind

- **"Free download" does not mean FOSS.** Many free apps are proprietary and pay for themselves with ads or your data. Check the license. A FOSS project links to its source code.
- **Your files are portable.** Use open formats where you can, such as ODF (`.odt`, `.ods`), PNG, SVG, FLAC, Markdown and plain text. Then you are never locked in to one program.
- **Some work needs a specific tool.** If your school or job requires a proprietary program, that is fine. Use FOSS where it works for you.
- **Support the projects you use.** Report bugs, write docs or donate. See [Contributing to Open Source](/foss/contributing-to-open-source/).

## See also

- [Free and Open Source Software (FOSS)](/foss/)
- [Self-Hosting](/self-hosting/)
