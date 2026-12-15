---
title: Backups and Maintenance
description: Back up self-hosted services safely, dump databases correctly, keep things updated and watch for problems.
sidebar:
  order: 5
---

Setting up a service takes an afternoon. Keeping it safe and working takes a little time every week, for as long as you run it. This page covers what to back up, how to back up databases correctly, how often to update, and how to notice problems before your users (or your family) do.

## What to back up

For a typical Docker Compose setup, back up:

- **Your Compose files** and any `.env` files (these may contain passwords, so keep the backup secure).
- **Volumes and bind-mounted folders**: this is where your actual data lives, such as `/srv/nextcloud/data`.
- **Database dumps** (see below).
- **Reverse proxy and system config**, such as `/etc/caddy/Caddyfile`.
- **Notes on how you set things up.** Future you will thank you.

You do **not** need to back up container images. They can be downloaded again.

For general backup strategy, including the 3-2-1 rule and choosing where to store copies, read [Backups](/security/backups/).

## Databases: dump, don't copy

:::danger[Copying a live database can give you a broken backup]
If you copy a database's files while the database is running, the copy may be caught halfway through a write. It might look fine and then fail to restore when you need it. Either **dump** the database with its own tool, or **stop** the service before copying its files.
:::

A **dump** is a file that contains everything needed to recreate the database. Run the dump tool inside the database container. The `-T` flag stops Compose from allocating a terminal, so the output is written cleanly to the file.

**PostgreSQL:**

```bash
sudo docker compose exec -T db pg_dump -U myuser mydb > mydb-$(date +%F).sql
```

**MariaDB / MySQL:**

```bash
sudo docker compose exec -T db sh -c 'mariadb-dump --single-transaction -u root -p"$MARIADB_ROOT_PASSWORD" --all-databases' > all-$(date +%F).sql
```

Replace `db`, `myuser` and `mydb` with the service name, user and database from your Compose file. The single quotes in the MariaDB example make the password variable expand **inside** the container, where the official image stores it.

To restore a PostgreSQL dump into an empty database:

```bash
sudo docker compose exec -T db psql -U myuser mydb < mydb-2026-01-31.sql
```

Some apps (for example Nextcloud) have their own backup instructions or put the app in "maintenance mode" during backups. Check each app's docs.

**Simplest safe option:** for small setups, `docker compose down`, copy the folder, then `docker compose up -d`. A few minutes of downtime at night is fine for most home services.

## Backup tools

Copying files by hand is a start, but a proper backup tool gives you **deduplication** (unchanged data is stored only once), **encryption** and **many versions** to go back to. Two well-established FOSS choices:

- [restic](https://restic.net/): simple, one binary, supports local disks, SFTP and many cloud storage providers.
- [BorgBackup](https://www.borgbackup.org/): fast and space-efficient, works over SSH. [borgmatic](https://torsion.org/borgmatic/) adds a config file and can dump databases for you.

A minimal restic example to a USB disk:

```bash
restic init --repo /mnt/backupdisk/restic       # once: create the repository (asks for a password)
restic --repo /mnt/backupdisk/restic backup /srv /etc/caddy
restic --repo /mnt/backupdisk/restic snapshots  # list backups
```

:::caution
If you lose the repository password, the backup cannot be decrypted. Store it in your password manager, **and** somewhere that does not depend on your server being up.
:::

Run backups automatically, with a cron job or systemd timer, so they do not depend on you remembering.

### Test your restores

A backup you have never restored is a hope, not a backup. Every few months, restore a service onto another machine or a fresh folder and check that it actually works.

## Updates

| What | How often | Notes |
| --- | --- | --- |
| OS security updates | Automatically, or at least weekly | Debian/Ubuntu: `unattended-upgrades`. Fedora: `dnf-automatic`. Arch: update by hand and read the news on archlinux.org first. |
| Container images | Every week or two | `docker compose pull` then `docker compose up -d`. Read release notes first. |
| Major versions (apps, databases) | When you have time to watch them | Back up first. Follow the project's upgrade guide; databases often need a dump and restore between major versions. |
| Reboots | After kernel updates | On Debian/Ubuntu, the file `/var/run/reboot-required` appears when a reboot is needed. |

On Debian/Ubuntu, turn on automatic security updates with:

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

**Critical security fixes** for anything exposed to the internet should be applied as soon as you can. Subscribe to release announcements (many projects offer an RSS feed of GitHub releases) for the apps you run.

## Monitoring

Find problems early:

- **Uptime:** [Uptime Kuma](/self-hosting/starter-services/) can alert you when a service stops responding. Also monitor that your backup job ran.
- **Disk space:** full disks break databases. Check with `df -h`, and see how much Docker uses with `sudo docker system df`.
- **Disk health:** `sudo smartctl -H /dev/sda` (from the `smartmontools` package) shows whether a disk reports problems. The `smartd` service can email you.
- **Logs:** `sudo docker compose logs --tail 100` for a service, and `journalctl -p err -b` for system errors since the last boot.
- **Certificates:** Caddy renews them automatically, but an uptime monitor with certificate expiry checks catches failures.

## A simple maintenance routine

- **Weekly:** check alerts and disk space; update container images.
- **Monthly:** read through logs; check that backups ran and are a sensible size; remove services you no longer use.
- **Every few months:** test a restore; review who has accounts; check for new major versions.

## See also

- [Backups](/security/backups/)
- [Docker Basics](/self-hosting/docker-basics/)
- [Starter Services](/self-hosting/starter-services/)
