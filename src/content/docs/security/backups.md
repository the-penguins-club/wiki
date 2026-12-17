---
title: Backups
description: Protect your files from disk failure, theft and ransomware with the 3-2-1 rule, FOSS backup tools, encryption and test restores.
sidebar:
  order: 6
---

Every drive eventually fails. Laptops get lost, phones get dropped, and ransomware or a mistyped command can wipe files in seconds. A good backup turns these disasters into minor annoyances. This page explains a simple backup strategy and the FOSS tools to follow it on Linux.

## The 3-2-1 rule

A widely used rule of thumb:

- **3** copies of your important data (the original plus two backups).
- **2** different types of storage (for example, your laptop's SSD and an external drive).
- **1** copy off-site (at a friend's or family member's place, or in cloud storage).

The off-site copy protects you from fire, flood and theft, which would destroy everything in one place. Many people also keep one copy **offline** (a drive that is unplugged when not in use), so ransomware or an accident can't reach it.

:::note
A sync tool (Syncthing, Nextcloud, Dropbox) is **not** a backup on its own. If you delete or corrupt a file, the change syncs everywhere. A backup keeps older versions you can go back to.
:::

## What to back up

Start with the things you can't replace:

- Your home folder: documents, photos, projects, and dotfiles (configuration files like `~/.bashrc`).
- Your password manager vault and 2FA recovery codes.
- SSH and GPG keys (encrypted).
- On servers: data directories, databases (use a proper dump, not just copying live files) and configuration in `/etc`.

You usually don't need to back up the operating system itself; you can reinstall it. A list of installed packages is enough to rebuild.

## System snapshots vs data backups

These solve different problems.

### Timeshift: system snapshots

[Timeshift](https://github.com/linuxmint/timeshift) takes snapshots of your **system files** so you can roll back after a bad update or a broken configuration. It works with rsync or Btrfs snapshots.

By default, Timeshift **excludes your personal files**. It is not a replacement for backing up your data, and its snapshots usually live on the same disk, so they don't help if the disk dies.

### Data backup tools

| Tool | Interface | Good for |
| --- | --- | --- |
| **Déjà Dup** | Graphical (GNOME's "Backups" app) | Beginners backing up their home folder to a drive or network storage |
| **restic** | Command line | Fast, encrypted, deduplicated backups to local disks, SFTP servers or cloud storage |
| **Borg** (BorgBackup) | Command line | Encrypted, deduplicated, compressed backups to local disks or SSH servers |

"Deduplicated" means repeated data is only stored once, so daily backups take little extra space. If you like Borg but prefer a GUI, Vorta is a graphical front end for it.

All of these are in the repositories of major distros.

### A quick restic example

Back up your Documents to an external drive mounted at `/media/backup`:

```bash
restic init --repo /media/backup/restic-repo
restic backup --repo /media/backup/restic-repo ~/Documents
restic snapshots --repo /media/backup/restic-repo
```

`init` creates an encrypted repository and asks for a password; **store that password in your password manager**. Run `backup` regularly (manually, or with a systemd timer or cron job).

## Encrypt your backups

A backup drive holds the same private data as your computer, so it needs the same protection, especially the off-site copy.

- restic and Borg encrypt by default when you set up a repository.
- Déjà Dup offers to encrypt backups with a password.
- For a plain external drive, you can format it with LUKS encryption (GNOME Disks offers this option).

:::caution[Don't lose the key]
An encrypted backup without its password is useless. Keep the password somewhere you can reach even if your computer is gone, such as your password manager (which is itself backed up) or a printed copy in a safe place.
:::

## Test your restores

A backup you've never restored from is just a hope. Problems such as missing folders, wrong passwords or corrupted drives only show up when you try.

- After setting up backups, restore a few files to a different folder and open them.
- Repeat every few months, and after changing your setup.
- restic has `restic check` and Borg has `borg check` to verify repository integrity. These don't replace actually restoring files.
- Imagine your laptop is gone: could you get your files back using only what's off-site?

Example restic restore to a temporary folder:

```bash
restic restore latest --repo /media/backup/restic-repo --target /tmp/restore-test
```

## Make it automatic

Backups you have to remember to run will be forgotten. Déjà Dup can schedule backups for you. For restic or Borg, use a systemd timer or cron job, and check now and then that new backups are appearing.

## See also

- [Hardening Linux](/security/hardening-linux/): disk encryption with LUKS.
- [Threat Modeling](/security/threat-modeling/)
- [GPG Basics](/security/gpg-basics/): encrypt individual files.
