---
title: GPG Basics
description: Learn what GPG is, how to create a key, encrypt and decrypt files, and verify signatures on downloads such as Linux ISOs.
sidebar:
  order: 7
---

GPG (GNU Privacy Guard, also called GnuPG) is a free implementation of the OpenPGP standard. It lets you **encrypt** files so only certain people can read them, and **sign** files so others can check they came from you and weren't changed. Even if you never encrypt anything, GPG is worth knowing because Linux distros and many FOSS projects use it to sign their downloads.

GPG is preinstalled on almost every Linux distro as the `gpg` command. This page covers the commands most people need.

## How it works, briefly

GPG uses **public-key cryptography**. You have a key pair:

- A **public key** you share freely. Others use it to encrypt files for you and to check your signatures.
- A **private key** (or secret key) you keep to yourself, protected by a passphrase. You use it to decrypt files sent to you and to sign things.

Each key has a **fingerprint**, a long string of letters and numbers that uniquely identifies it. Comparing fingerprints is how you make sure you have the right key.

## Generate a key

```bash
gpg --full-generate-key
```

GPG asks a few questions:

- **Key type:** the default is fine. Recent GnuPG versions default to modern elliptic-curve keys.
- **Expiry:** setting an expiry date (for example 2 years) is good practice. You can extend it later, and an expired key limits the damage if you lose access to it.
- **Name and email:** these are attached to your public key, so others will see them.
- **Passphrase:** use a strong one (see [Passwords and 2FA](/security/passwords-and-2fa/)).

List your keys:

```bash
gpg --list-keys
gpg --list-secret-keys
```

## Share and import public keys

Export your public key to a file you can send to people or post on your website:

```bash
gpg --armor --export you@example.com > my-public-key.asc
```

`--armor` produces text instead of binary, so it's easy to paste into email or chat.

Import someone else's public key:

```bash
gpg --import their-public-key.asc
```

:::caution[Check the fingerprint]
Anyone can create a key with any name and email. Before trusting an imported key, compare its fingerprint (shown by `gpg --fingerprint their@example.com`) with one you got from the person directly, or from an official source you trust.
:::

## Encrypt and decrypt a file

### For another person

Encrypt `notes.txt` so only the owner of a public key can read it:

```bash
gpg --encrypt --recipient friend@example.com notes.txt
```

This creates `notes.txt.gpg`. Add `--recipient you@example.com` as well if you want to be able to decrypt it yourself.

### With just a passphrase

To protect a file with a passphrase, without any keys (useful for your own files):

```bash
gpg --symmetric notes.txt
```

### Decrypt

```bash
gpg --output notes.txt --decrypt notes.txt.gpg
```

GPG works out which key or passphrase is needed and asks you for it.

:::note
The original unencrypted file is left in place. Delete it yourself if you only want to keep the encrypted copy, but remember that deleting a file doesn't always erase it from SSDs. Full-disk encryption is the better protection for files at rest.
:::

## Sign and verify

A **signature** proves a file was signed by a particular private key and hasn't changed since.

Create a separate signature file for `release.tar.gz`:

```bash
gpg --armor --detach-sign release.tar.gz
```

This creates `release.tar.gz.asc`. Anyone with your public key can check it:

```bash
gpg --verify release.tar.gz.asc release.tar.gz
```

## Example: verifying a Linux ISO

Distros publish a checksum file listing the hash (a fingerprint of the file's contents) of each ISO, and sign that checksum file with GPG. Verifying both proves your ISO is the genuine, unmodified one. The exact file names vary by distro; this example follows Ubuntu, which publishes `SHA256SUMS` and `SHA256SUMS.gpg`.

1. Download the ISO, `SHA256SUMS` and `SHA256SUMS.gpg` into the same folder from the official site.
2. Import the distro's signing key, following the instructions on the distro's official website, and check its fingerprint against the one published there.
3. Verify the signature on the checksum file:

   ```bash
   gpg --verify SHA256SUMS.gpg SHA256SUMS
   ```

   Look for `Good signature from` followed by the distro's key name.
4. Check the ISO against the checksum file:

   ```bash
   sha256sum --check --ignore-missing SHA256SUMS
   ```

   You should see your ISO's file name followed by `OK`.

You may also see `WARNING: This key is not certified with a trusted signature!`. That only means you haven't formally marked the key as trusted in GPG. It's fine as long as you checked the fingerprint against the official source in step 2. A **bad** signature, or a checksum that fails, means you should not use the file.

## Keep your private key safe

- Protect it with a strong passphrase.
- Back it up, encrypted and offline (for example on a USB drive kept somewhere safe):

  ```bash
  gpg --armor --export-secret-keys you@example.com > private-key-backup.asc
  ```

  Treat this file like the key itself. Never upload it or send it to anyone.
- GnuPG automatically creates a **revocation certificate** when you generate a key, stored in `~/.gnupg/openpgp-revocs.d/`. If your key is ever lost or stolen, publishing it tells others to stop trusting the key. Back it up along with your key.
- Advanced users can keep the private key on a hardware security key or smartcard, so it never sits on the computer's disk.

## See also

- [Email Privacy](/privacy/email-privacy/): using PGP with email, and its limits.
- [Backups](/security/backups/)
- [GnuPG official site](https://gnupg.org/)
