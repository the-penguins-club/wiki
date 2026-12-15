---
title: Starter Services
description: Beginner-friendly services to self-host, from file sync and media servers to ad blocking and uptime monitoring.
sidebar:
  order: 4
---

These are popular, well-maintained FOSS projects that are good first steps into self-hosting. Each one has official documentation and, in most cases, an official container image you can run with [Docker Compose](/self-hosting/docker-basics/). For each, you will find what it does and what to watch out for.

:::tip[Read the official docs]
Always install from the project's own documentation, not a random blog post. Guides go out of date quickly, and the docs tell you which volumes hold your data and which settings matter.
:::

## Uptime Kuma: know when things break

[Uptime Kuma](https://github.com/louislam/uptime-kuma) is a monitoring dashboard. It checks your websites and services every minute or so and alerts you (by email, Matrix, ntfy, Telegram and many others) when one goes down. It is a single container with a simple web interface, which makes it a perfect first project. **Watch out:** if it runs on the same machine as everything else, it cannot tell you when that whole machine is down. Running a second copy somewhere else, even on a Raspberry Pi at a friend's house, fixes that.

## Pi-hole or AdGuard Home: network-wide ad blocking

[Pi-hole](https://pi-hole.net/) and [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) are DNS servers for your home network that block requests to known advertising and tracking domains. Point your router's DNS setting at them and every device on the network benefits, including smart TVs and phones. **Watch out:** if the server goes down, nothing on your network can look up names, so the "internet stops working". Keep a fallback plan (like knowing how to switch your router back to its default DNS). Never expose a DNS server to the whole internet; it can be abused in attacks. Some sites break when a tracking domain is blocked, so learn how to allowlist a domain.

## Syncthing: sync files between your devices

[Syncthing](https://syncthing.net/) keeps folders in sync between your computers and phone, directly from device to device. There is no central server to set up, and data is encrypted in transit. It is an easy win because it needs no domain, no reverse proxy and no open ports. **Watch out:** sync is **not** a backup. If you delete or corrupt a file on one device, the change is synced to all of them. Turn on file versioning in the folder settings, and keep real backups.

## Jellyfin: your own media server

[Jellyfin](https://jellyfin.org/) organises your films, TV shows and music and streams them to browsers, phones and TV apps. It is fully FOSS, with no paid tier. **Watch out:** transcoding (converting video on the fly for devices that cannot play the original format) uses a lot of CPU. A Raspberry Pi will struggle; a machine with hardware video acceleration (for example a recent Intel CPU with Quick Sync) helps a lot. Only stream media you have the right to use, and think carefully before exposing it to the internet; using a VPN is simpler and safer.

## Gitea or Forgejo: your own Git hosting

[Gitea](https://about.gitea.com/) and [Forgejo](https://forgejo.org/) are lightweight, GitHub-like web interfaces for Git repositories, with issues, pull requests and CI. Forgejo started as a community fork of Gitea and is the software behind Codeberg. Either one runs comfortably on a Raspberry Pi. **Watch out:** if you allow public sign-ups, spam accounts will appear within days. Disable open registration unless you need it. For SSH access to repositories you will need to map an extra port; see the project's docs.

## Nextcloud: files, calendar and contacts

[Nextcloud](https://nextcloud.com/) is a self-hosted replacement for Google Drive or Dropbox, with apps for calendars, contacts, notes and much more. It has desktop and mobile sync clients. **Watch out:** Nextcloud is a big PHP application with a database, a cache and background jobs. It is more work to run and update than the other projects here, and updates must go one major version at a time. The official "Nextcloud All-in-One" (AIO) Docker setup handles much of this for you and is the recommended way for beginners. Do not install too many extra apps, and keep good backups before every upgrade.

## Vaultwarden: password manager server

[Vaultwarden](https://github.com/dani-garcia/vaultwarden) is a lightweight server that works with the official Bitwarden apps and browser extensions. **It is an unofficial, community project and is not made or supported by Bitwarden.** It is popular because it is much lighter than the official server. **Watch out:** this holds every password you have, so the stakes are high:

- Do not make it your first project. Get comfortable with updates and backups first.
- The web vault only works over HTTPS, so you need a [reverse proxy](/self-hosting/reverse-proxy/) with a valid certificate.
- Turn off open sign-ups after creating your accounts, and protect or disable the admin page.
- Back up its data folder regularly and test a restore. Your devices keep an offline copy of the vault, but do not rely on that.
- Consider keeping it reachable only over a VPN.

## Suggested order

1. **Uptime Kuma**: learn Docker Compose with something harmless.
2. **Syncthing** and **Pi-hole/AdGuard Home**: useful every day, no public exposure needed.
3. **Jellyfin** and **Gitea/Forgejo**: bigger apps with more data.
4. **Nextcloud** and **Vaultwarden**: once you have working, tested [backups](/self-hosting/backups-and-maintenance/).

## See also

- [Docker Basics](/self-hosting/docker-basics/)
- [Reverse Proxy and HTTPS](/self-hosting/reverse-proxy/)
- [FOSS Alternatives](/foss/foss-alternatives/)
