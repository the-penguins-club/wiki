---
title: SSH Security
description: Set up key-based SSH logins, use an SSH config file, and harden an SSH server without locking yourself out.
sidebar:
  order: 5
---

SSH (Secure Shell) lets you log in to and control another computer over the network, usually a server or a Raspberry Pi. Any SSH server on the internet gets constant automated login attempts from bots. This page shows how to switch from passwords to keys, keep your connections organised, and harden the server safely.

It assumes you can already log in to a server with `ssh user@host` and have `sudo` access there.

## Why keys beat passwords

With key-based authentication you have a **key pair**:

- A **private key** that stays on your computer and must never be shared.
- A **public key** that you copy to every server you want to log in to.

Bots can guess passwords, but they cannot guess a modern private key. Keys can also be protected by a passphrase, so a stolen key file is not enough on its own.

## Create a key pair

On your own computer (not the server):

```bash
ssh-keygen -t ed25519 -C "laptop"
```

- `-t ed25519` picks the Ed25519 algorithm: modern, fast and secure.
- `-C` adds a comment to help you recognise the key later.

Accept the default location (`~/.ssh/id_ed25519`) and **set a passphrase** when asked. This creates two files:

- `~/.ssh/id_ed25519`: your private key. Keep it secret.
- `~/.ssh/id_ed25519.pub`: your public key. Safe to share.

Most desktop environments run an SSH agent that remembers your passphrase for the session, so you don't have to type it every time.

## Copy the public key to the server

```bash
ssh-copy-id user@server.example.com
```

This appends your public key to `~/.ssh/authorized_keys` on the server and sets sensible permissions. Now test it:

```bash
ssh user@server.example.com
```

You should be asked for your **key passphrase** (or nothing, if your agent has it), not the server account's password.

## Use an SSH config file

Instead of typing long commands, give each server a short name in `~/.ssh/config`:

```text title="~/.ssh/config"
Host pi
    HostName 192.168.1.50
    User penguin

Host myserver
    HostName server.example.com
    User admin
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

Now `ssh pi` or `ssh myserver` is enough. The same names work with `scp`, `rsync` and `git`.

## Harden the SSH server

Once key login works, you can turn off password logins and direct root logins on the server.

:::danger[Do not lock yourself out]
Keep your current SSH session **open** while you make these changes. Open a **second** terminal and test a fresh login before you close the first one. If something is wrong, use the first session to fix it. On a remote server without console access, a mistake here can lock you out permanently.
:::

Many distros support drop-in files, which survive package updates better than editing the main file. Create a new file:

```bash
sudoedit /etc/ssh/sshd_config.d/10-hardening.conf
```

With this content:

```ini title="/etc/ssh/sshd_config.d/10-hardening.conf"
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

- `PasswordAuthentication no`: only keys are accepted.
- `KbdInteractiveAuthentication no`: closes another password-style login path.
- `PermitRootLogin no`: nobody can log in directly as root. Log in as a normal user and use `sudo`.

:::note
For drop-in files to work, the main `/etc/ssh/sshd_config` must contain an `Include /etc/ssh/sshd_config.d/*.conf` line near the top. Current Debian, Ubuntu and Fedora have it. If yours doesn't, edit `/etc/ssh/sshd_config` directly instead. In sshd, the **first** value set for an option wins, which is why the drop-in uses a low number like `10-`.
:::

### Check the configuration, then reload

Always test the config for errors before applying it:

```bash
sudo sshd -t
```

No output means no errors. Then reload the service:

```bash
sudo systemctl reload ssh     # Debian/Ubuntu
sudo systemctl reload sshd    # Fedora, Arch
```

To confirm which settings sshd is actually using:

```bash
sudo sshd -T | grep -Ei 'passwordauthentication|permitrootlogin'
```

Now, **from a second terminal**, log in again with `ssh user@server`. Only close your original session once this works.

## fail2ban

[fail2ban](https://github.com/fail2ban/fail2ban) watches log files for repeated failed logins and temporarily bans the offending IP addresses with a firewall rule. With password login disabled, bots can't get in anyway, but fail2ban cuts down log noise and wasted resources.

It's packaged on all major distros as `fail2ban`. Configure it by creating `/etc/fail2ban/jail.local` (don't edit `jail.conf`, which updates overwrite) and enabling the `sshd` jail. Be careful not to ban your own IP address while testing.

## Other good habits

- Use a different key per device, so you can remove one lost laptop's key without affecting the others.
- Remove old keys from `~/.ssh/authorized_keys` on your servers.
- Never copy your private key to a server or paste it into a chat.
- Back up your private key securely (an encrypted backup), or be ready to replace it.
- Changing the SSH port reduces log noise from bots but is not real security on its own.

## See also

- [Hardening Linux](/security/hardening-linux/): firewalls and updates for the same server.
- [Passwords and 2FA](/security/passwords-and-2fa/)
- [Backups](/security/backups/)
