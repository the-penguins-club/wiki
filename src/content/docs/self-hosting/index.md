---
title: Self-Hosting
description: What self-hosting is, the pros and cons, and what hardware you need to run your own services.
sidebar:
  order: 1
---

**Self-hosting** means running services yourself instead of using someone else's. Instead of storing files on Google Drive, you run Nextcloud. Instead of a cloud password manager, you run your own sync server. This section explains how to get started safely, even if you have never run a server before.

## Why self-host?

- **Control over your data.** Your files and messages live on hardware you control, not on a company's servers.
- **Privacy.** No one is scanning your data for ads or training material.
- **Learning.** Self-hosting teaches you Linux, networking, DNS, containers and security in a hands-on way. Many people in IT got their start with a home server.
- **No subscriptions** for things you can run yourself, and no surprise shutdowns or price changes.
- **It is fun.** Building your own "home lab" is a hobby in itself.

## Why not?

Self-hosting is rewarding, but be honest with yourself about the costs.

- **You are the admin.** When something breaks at 2 a.m., there is no support team. You fix it.
- **Security is your job.** A service exposed to the internet will be scanned by bots within minutes. You must keep it updated and configured safely.
- **Uptime.** Power cuts, a dead disk or an ISP outage take your service down. Big providers have redundancy; your old laptop does not.
- **Backups are your job too.** If your only copy of your family photos is on one disk at home, one failure can lose them. See [Backups and Maintenance](/self-hosting/backups-and-maintenance/).
- **Time.** Setup is the easy part. Updates and maintenance go on forever.

:::tip[Start with low-stakes services]
Do not move your only copy of important data, or your password manager, onto a server on day one. Start with something you can afford to lose, like a media server or an uptime monitor. Move critical things over once you trust your setup and your backups.
:::

## What you need

You do not need expensive hardware. Common starting points:

| Option | Good for | Things to know |
| --- | --- | --- |
| **Old laptop or desktop** | Free if you already have one; plenty of power for most services | Uses more electricity than a Pi. A laptop's battery acts as a small built-in UPS (backup power). |
| **Raspberry Pi** or similar single-board computer | Low power, quiet, small | Use a good power supply. SD cards wear out; boot from an SSD if you can. ARM CPU, so check that the software supports it (most popular images do). |
| **Mini PC** (used office PCs are cheap) | Quiet, low power, more powerful than a Pi | A good middle ground |
| **VPS** (Virtual Private Server) rented from a hosting provider | A public IP address, good uptime, no hardware at home | Monthly cost. Your data is on someone else's hardware. Exposed to the internet from the start, so security matters immediately. |

You will also need:

- **A Linux server OS.** Debian and Ubuntu Server are popular, well-documented choices. Raspberry Pi OS (Lite) is based on Debian.
- **Basic command-line skills.** See the [Linux section](/linux/).
- **SSH access** to manage the machine remotely. See [SSH](/security/ssh/).
- **Optional: a domain name**, if you want to reach services by name over HTTPS.

## Home network and legal notes

These points are general. Check your own situation.

- **Your ISP's terms.** Some residential internet plans forbid running servers, or block common ports like 80 and 443. Some ISPs put many customers behind one shared public IP address (called CGNAT), which makes it impossible to open ports to the internet from home.
- **You do not need to open ports at all** to use services privately. A VPN like Tailscale or WireGuard lets your own devices reach your server from anywhere without exposing it to the public. See [Reverse Proxy and HTTPS](/self-hosting/reverse-proxy/).
- **Hosting other people's data.** If you host services for friends or a group, you are responsible for their data. Data protection laws in your country may apply.
- **Content.** You are responsible for what is served from your server, including anything other users upload.
- **VPS providers** have acceptable use policies. Read them.

## In this section

- [Docker Basics](/self-hosting/docker-basics/): run services in containers with Docker and Docker Compose
- [Reverse Proxy and HTTPS](/self-hosting/reverse-proxy/): use Caddy to serve your services with automatic HTTPS, and keep admin panels private
- [Starter Services](/self-hosting/starter-services/): beginner-friendly projects to self-host first
- [Backups and Maintenance](/self-hosting/backups-and-maintenance/): back up your data, apply updates and monitor your services

## See also

- [FOSS Alternatives](/foss/foss-alternatives/)
- [Security](/security/)
