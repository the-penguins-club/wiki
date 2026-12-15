---
title: SSH Keys for Git
description: Create an ed25519 SSH key, add it to GitHub, test the connection and use the same kind of key to sign your commits.
sidebar:
  order: 3
---

Pushing to GitHub over HTTPS needs a personal access token, which is awkward to type and store. An **SSH key** is the more convenient option: set it up once, and `git push` just works. This page shows how to create a key, add it to GitHub, and optionally sign your commits with SSH. The same steps work for GitLab and Codeberg, with slightly different menus.

## How SSH keys work

An SSH key comes as a **pair** of files:

- The **private key** (`~/.ssh/id_ed25519`) stays on your computer. Never share it, upload it or paste it anywhere.
- The **public key** (`~/.ssh/id_ed25519.pub`) is safe to share. You give it to GitHub.

When you connect, your computer proves it has the private key without ever sending it. For a deeper explanation, and for using keys to log into servers, see [SSH](/security/ssh/).

## 1. Check for an existing key

```bash
ls ~/.ssh
```

If you already see `id_ed25519` and `id_ed25519.pub`, you can reuse that key and skip to step 3.

## 2. Generate a new key

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

- `-t ed25519` picks the Ed25519 algorithm: modern, fast, with short keys. It is the type GitHub recommends.
- `-C` adds a comment to help you recognise the key later. Your email or something like `laptop-2026` works.

Press Enter to accept the default file location. Then **enter a passphrase**. The passphrase encrypts the private key on disk, so a stolen laptop or backup does not give away access to your accounts.

:::caution
Do not overwrite an existing key if ssh-keygen asks. Any server or service that uses the old key would stop accepting you.
:::

### Avoid typing the passphrase every time

An **ssh-agent** holds your unlocked key in memory for the session. Most Linux desktops (GNOME, KDE) start one automatically and will ask for the passphrase the first time the key is used. Otherwise, add it by hand:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

## 3. Add the public key to GitHub

Print the **public** key and copy the whole line:

```bash
cat ~/.ssh/id_ed25519.pub
```

It looks like `ssh-ed25519 AAAAC3Nza... you@example.com`.

On GitHub, go to **Settings → SSH and GPG keys → New SSH key**. Give it a title such as the name of your computer, leave the key type as **Authentication Key**, paste the key and save.

## 4. Test the connection

```bash
ssh -T git@github.com
```

The first time, SSH shows the server's fingerprint and asks if you want to continue. Compare it with the fingerprints GitHub publishes in its documentation (search for "GitHub's SSH key fingerprints" on docs.github.com), then type `yes`.

If everything works, you will see:

```text
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

That message is expected. It means the key works.

If you get `Permission denied (publickey)`, check that you added the `.pub` file's contents, and that the key is loaded with `ssh-add -l`.

## 5. Use SSH addresses for your repositories

Clone with the SSH address (the **SSH** tab under GitHub's **Code** button):

```bash
git clone git@github.com:you/project.git
```

To switch an existing clone from HTTPS to SSH:

```bash
git remote set-url origin git@github.com:you/project.git
git remote -v
```

## Signing commits with SSH

Anyone can set `user.name` and `user.email` to anything, so a commit's author is easy to fake. **Signing** your commits proves they came from you. GitHub then shows a **Verified** badge next to them. Git 2.34 and later can sign with an SSH key, so you do not need to set up GPG.

Tell Git to sign with your SSH key:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

Then add the **same public key to GitHub a second time**, in **Settings → SSH and GPG keys → New SSH key**, but this time choose **Signing Key** as the key type. A key added only as an authentication key is not used to verify signatures.

Your next commits will be signed. To check signatures on your own machine with `git log --show-signature`, Git also needs an "allowed signers" file listing trusted keys. See the `gpg.ssh.allowedSignersFile` option in `git help config`.

:::note
The setting is called `gpg.format` for historical reasons. You do not need GPG installed to sign with SSH.
:::

## Good habits

- Use a **passphrase** on your private key.
- Use **one key per device**, so you can revoke a lost laptop's key without touching the others.
- **Remove old keys** from GitHub when you stop using a device.
- Back up your private key only to encrypted storage, or simply generate a new key if you lose it.

## See also

- [SSH](/security/ssh/)
- [Git Basics](/dev-tools/git-basics/)
- [Contributing to Open Source](/foss/contributing-to-open-source/)
