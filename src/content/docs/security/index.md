---
title: Cyber Security and Internet Safety
description: An overview of everyday cyber security for Linux users, from common threats to passwords, updates, SSH and backups.
sidebar:
  order: 1
---

Cyber security is the practice of protecting your devices, accounts, networks and data from digital attacks. It is not only for professionals: a few good habits stop most of the attacks that ordinary people actually face. This section starts with the basics and then goes deeper into Linux-specific topics.

## What security protects

Good security aims for three things, often called the "CIA triad":

- **Confidentiality:** only the right people can read your data.
- **Integrity:** nobody can change your data or software without you noticing.
- **Availability:** your data and systems are there when you need them.

## Common threats

These are the risks you are most likely to meet online:

- **Malware:** harmful software, such as viruses or ransomware (which encrypts your files and demands payment).
- **Phishing:** fake emails, messages or websites that trick you into giving away passwords or personal details.
- **Password attacks:** guessing weak passwords, or reusing passwords leaked from another site ("credential stuffing").
- **Man-in-the-middle attacks:** someone on the same network intercepting or changing your traffic.
- **Unpatched software:** known security bugs that attackers exploit on systems that have not been updated.

## Everyday habits

### Accounts and passwords

- Use a long, unique password for every account. A password manager makes this easy.
- Turn on two-factor authentication (2FA), which asks for a second proof of identity after your password.

See [Passwords and 2FA](/security/passwords-and-2fa/) for details.

### Browsing and email

- Check the address bar before you type a password. Phishing sites often use look-alike domains.
- Do not open unexpected attachments or click links in urgent or suspicious messages.
- Check the real sender address, not just the display name.
- Only download software from your distro's repositories or the project's official site.

### Social media

- Review your privacy settings and keep profiles private where possible.
- Share less: birthdays, home addresses, and live locations help attackers and scammers.
- Be careful with friend or follow requests from people you do not know.

### Public Wi-Fi

Public networks can be monitored or faked (an attacker can create a hotspot with a familiar name).

- Avoid logging in to sensitive accounts on untrusted networks.
- Make sure sites use HTTPS. A VPN can help on networks you do not trust; see [DNS and VPNs](/privacy/dns-and-vpns/).
- Turn off file sharing and automatic connection to open networks.

### Updates

Updates fix security holes. Update your operating system, browser and apps regularly, and turn on automatic security updates where you can. On Linux, see [Hardening Linux](/security/hardening-linux/).

### Firewalls and antivirus

- A **firewall** controls which network connections are allowed in and out of your machine.
- **Antivirus** software scans for known malware. On Linux desktops, keeping the system updated and installing software only from trusted sources matters far more than antivirus. ClamAV is a FOSS scanner if you need one, for example to check files you will share with Windows users.

### Backups

Hardware fails, laptops get stolen, and ransomware happens. Keep regular backups, keep at least one copy away from your computer, and test that you can restore them. See [Backups](/security/backups/).

:::tip[Start with a threat model]
You cannot protect against everything, and you don't need to. Working out what you are protecting, and from whom, helps you spend your effort where it matters. Start with [Threat Modeling](/security/threat-modeling/).
:::

## In this section

- [Threat Modeling](/security/threat-modeling/): decide what to protect and from whom.
- [Passwords and 2FA](/security/passwords-and-2fa/): passphrases, password managers and second factors.
- [Hardening Linux](/security/hardening-linux/): updates, firewalls, disk encryption and other basics.
- [SSH Security](/security/ssh/): key-based logins and a safer SSH server.
- [Backups](/security/backups/): the 3-2-1 rule and tools to follow it.
- [GPG Basics](/security/gpg-basics/): encrypt files and verify signatures.

## See also

- [Privacy on the Internet](/privacy/): the privacy side of staying safe online.
