---
title: Threat Modeling
description: A simple way to decide what you need to protect, who from, and how much effort it is worth.
sidebar:
  order: 2
---

Security advice online can be overwhelming. One guide says "use Tor for everything", another says "just use a password manager". Both can be right, for different people. **Threat modeling** is how you work out which advice fits *you*. It is a short, structured way of thinking about your risks before you pick tools.

This page is for anyone who has ever wondered "how paranoid should I be?"

## Key words

- **Asset:** something you value and want to protect, such as your messages, photos, passwords, or the fact that you attend a certain meeting.
- **Adversary (or threat actor):** a person or group who might want your assets, such as a scammer, an abusive ex, a school administrator, or a government agency.
- **Threat:** a specific thing that could go wrong, such as "my laptop is stolen and someone reads my files".

## The five questions

The Electronic Frontier Foundation (EFF) suggests answering five questions. Write your answers down; it makes them clearer.

### 1. What do I want to protect?

List your assets. Be concrete: "my email account", "my research notes", "the names of people I talk to", "my home address". Some of these are data, some are relationships, and some are your physical safety.

### 2. Who do I want to protect it from?

List your likely adversaries. For most people this means criminals looking for easy targets (phishing, password reuse, ransomware). Some people also face people they know personally, employers, or more powerful adversaries.

### 3. How likely is it that I will need to protect it?

Think about real risk, not just possibility. A random scammer trying leaked passwords against your account is very likely. A spy agency targeting a typical student is very unlikely. Focus on the threats that are both likely and harmful.

### 4. How bad are the consequences if I fail?

Losing a game save is annoying. Losing your thesis, your savings, or having your location revealed to someone dangerous is much worse. The worse the consequences, the more effort that asset deserves.

### 5. How much trouble am I willing to go through?

Every security measure has a cost: money, time, convenience, or friction with friends. Be honest about what you will actually keep doing. A simple habit you stick with beats a perfect setup you give up after a week.

## Example personas

These are made-up examples to show how answers change from person to person.

### A student

- **Protects:** university and email accounts, coursework, personal photos, social media.
- **From:** phishing, password reuse after a data breach, laptop theft, nosy acquaintances.
- **Likely steps:** a password manager, 2FA on email and important accounts, automatic updates, full-disk encryption on the laptop, and a backup of coursework.
- **Probably not needed:** Tails, burner phones, or running everything through Tor.

### An activist

- **Protects:** the identities of other members, contact lists, messages, plans, and their own physical safety.
- **From:** opponents, online harassers, and possibly the authorities, depending on the country.
- **Likely steps:** everything the student does, plus end-to-end encrypted messaging with disappearing messages, care with metadata (who talks to whom), separate accounts for activism, strong device encryption with a good passphrase, and thinking about what happens if a phone is seized.
- **Extra caution:** this persona should read guidance written for their specific situation and local laws.

### A sysadmin

- **Protects:** servers, customer or community data, admin credentials, SSH keys, and backups.
- **From:** automated scanners and bots that attack every server on the internet, targeted attackers, and their own mistakes.
- **Likely steps:** SSH keys instead of passwords, hardware security keys for admin accounts, a firewall, prompt updates, the principle of least privilege (give each account only the access it needs), and tested, offline backups.

## Turning answers into action

1. Pick your two or three most important assets.
2. For each one, write down the most likely way it could be lost or exposed.
3. Choose one or two steps that block that threat and that you will actually keep up.
4. Revisit your model when your life changes: a new job, a move, activism, or a public profile.

:::tip
Most people get the biggest improvement from three things: unique passwords in a password manager, two-factor authentication, and keeping software updated. Start there.
:::

## Further reading

The EFF's [Surveillance Self-Defense](https://ssd.eff.org/) guide explains threat modeling in more depth and has guides for specific situations.

## See also

- [Passwords and 2FA](/security/passwords-and-2fa/)
- [Secure Messaging](/privacy/secure-messaging/)
- [Backups](/security/backups/)
