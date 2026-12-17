---
title: Passwords and 2FA
description: How to create strong passphrases, use a password manager, and choose the safest kind of two-factor authentication.
sidebar:
  order: 3
---

Most account break-ins are not clever hacks. They happen because a password was weak, reused on a site that got breached, or typed into a phishing page. This page shows how to fix all three with passphrases, a password manager, and two-factor authentication (2FA).

## What makes a password strong

Attackers rarely guess passwords by hand. They use software that tries billions of combinations, starting with leaked passwords, dictionary words and common patterns like `Summer2026!`. A strong password is:

- **Long:** length matters more than odd symbols.
- **Random:** not based on your name, pet, birthday or a famous quote.
- **Unique:** never reused. If one site leaks it, attackers will try it everywhere else.

### Passphrases

For the few passwords you must remember (your password manager, your disk encryption, your computer login), use a **passphrase**: several random words strung together, for example `crater-velvet-mango-ladder-orbit-tulip`.

- Pick the words randomly. Dice and a word list (the "Diceware" method, with lists such as the EFF's) or your password manager's generator both work.
- Use at least five or six words. More words means more strength.
- Do not choose a meaningful sentence; humans are bad at being random.

## Password managers

A password manager stores all your passwords in an encrypted vault, unlocked by one strong passphrase. It can generate a random password for every site, fill them in for you, and warn you about reuse.

Two popular FOSS options:

| | KeePassXC | Bitwarden |
| --- | --- | --- |
| Where the vault lives | A local file you control | Bitwarden's servers (or one you self-host) |
| Syncing between devices | You sync the file yourself (for example with Syncthing) | Built in |
| Best for | People who want full control and no cloud | People who want easy sync across phone and computer |

KeePassXC is in the repositories of all major distros. Bitwarden has a browser extension, desktop app and mobile apps, and offers a free tier. Both are good choices; pick the one you will actually use.

:::tip
A password manager also helps against phishing: its browser extension only autofills on the real site's domain. If it doesn't offer to fill, stop and check the address.
:::

## Two-factor authentication

2FA means logging in needs something besides your password, usually something you *have* (a phone or a security key). Even if your password leaks, an attacker still needs that second factor.

### 2FA methods, from weakest to strongest

1. **SMS codes:** better than nothing, but codes can be intercepted, and attackers can take over your phone number by tricking your carrier (a "SIM swap").
2. **TOTP apps:** an app generates a six-digit code that changes every 30 seconds (TOTP stands for "time-based one-time password"). Much safer than SMS, but you can still be tricked into typing a code into a phishing site.
3. **Hardware security keys and passkeys:** a USB or NFC key (using the FIDO2/WebAuthn standard), or a passkey stored on your device or in your password manager. These are tied to the real website's domain, so they resist phishing. This is the strongest common option.

Use the strongest method a site offers. If you use hardware keys, register at least two (keep one as a spare in a safe place) so losing one doesn't lock you out.

### TOTP apps

Some well-known FOSS authenticator apps:

- **Aegis Authenticator** (Android): encrypted vault, easy encrypted backups. Available from F-Droid and Google Play.
- **Ente Auth** (Android, iOS, desktop): end-to-end encrypted sync across devices.
- **KeePassXC** (desktop): can store TOTP secrets alongside your passwords.

:::note
Keeping your TOTP codes in the same vault as your passwords is convenient, but it means one vault holds both factors. Whether that's acceptable depends on your [threat model](/security/threat-modeling/).
:::

## Recovery codes

When you turn on 2FA, most sites show a set of **recovery codes** (also called backup codes). Each one lets you log in once if you lose your second factor.

- Save them right away. Print them, or store them in your password manager or another safe place.
- Do not store them only on the phone that holds your authenticator app.
- If you use some of them, generate a new set.

:::caution[Back up your authenticator]
If your phone breaks and you have no backup of your TOTP app and no recovery codes, you can be locked out of your accounts for good. Turn on your authenticator's encrypted backup or export, and test that you can restore it.
:::

## Quick checklist

- [ ] Strong passphrase on your password manager, computer and disk encryption.
- [ ] A unique, generated password for every other account.
- [ ] 2FA on your email first (it can reset everything else), then banking, social media and code hosting.
- [ ] Recovery codes saved somewhere safe.
- [ ] Authenticator app backed up, or a spare hardware key registered.

## See also

- [Threat Modeling](/security/threat-modeling/)
- [SSH Security](/security/ssh/): keys instead of passwords for servers.
- [Email Privacy](/privacy/email-privacy/)
