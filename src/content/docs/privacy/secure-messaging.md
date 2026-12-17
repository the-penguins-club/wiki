---
title: Secure Messaging
description: What end-to-end encryption is, how Signal, Matrix and SimpleX compare, and why metadata matters as much as message content.
sidebar:
  order: 3
---

Your messages can be some of the most private data you have. Many popular chat apps can read them, store them for years, or hand them over when asked. This page explains end-to-end encryption, introduces the main FOSS messengers, and covers what encryption still can't protect.

## End-to-end encryption explained

Most messaging apps encrypt messages "in transit": between your phone and their server. The server can still read them.

**End-to-end encryption (E2EE)** goes further. Messages are encrypted on your device and can only be decrypted on the recipients' devices. The company running the server only ever sees scrambled data, so it can't read your messages, and neither can anyone who hacks or pressures that company.

Two related ideas:

- **Safety numbers / verification:** each conversation has a code (often shown as a number or QR code) that you can compare with your contact in person. If they match, nobody is secretly sitting in the middle.
- **Forward secrecy:** keys change constantly, so if one key is stolen, old messages stay protected.

## Signal

[Signal](https://signal.org/) is a free, open-source messenger run by a non-profit foundation. It's widely recommended as the best starting point for most people.

- End-to-end encryption is on for everything: messages, voice and video calls, and group chats.
- The Signal Protocol it uses is also used by several other apps, and is well studied.
- It collects very little metadata about its users.
- Disappearing messages can be set per chat.
- Desktop apps are available for Linux, but you need to set up Signal on a phone first.
- You need a phone number to register. You can hide it from other users by setting a **username** and changing who can find you by number in the privacy settings.

## Matrix and Element

[Matrix](https://matrix.org/) is an open standard for decentralised chat. **Element** is the most popular app for it.

- **Decentralised (federated):** anyone can run a Matrix server ("homeserver"), and users on different servers can talk to each other, a bit like email.
- No phone number needed.
- Private chats are end-to-end encrypted by default. Large public rooms are often unencrypted, because anyone can join them.
- Good for communities and group chats, and for people who want to self-host.
- Homeservers store more metadata (such as room memberships and who your contacts are) than Signal, so pick a server you trust or run your own.

## SimpleX

[SimpleX Chat](https://simplex.chat/) is a newer open-source messenger designed to minimise metadata. It has no user IDs at all, not even random ones. You connect to people by sharing a one-time link or QR code. It's a promising option for higher-risk users, but it's less widely used, so fewer of your contacts will be on it.

## Quick comparison

| | Signal | Matrix / Element | SimpleX |
| --- | --- | --- | --- |
| E2EE by default | Yes, always | Private chats yes | Yes, always |
| Account identifier | Phone number (can be hidden with a username) | Username on a homeserver | None |
| Self-hostable | No (practically) | Yes | Yes (relay servers) |
| Ease of use | Very easy | Moderate | Moderate |

## Metadata: the part encryption doesn't hide

**Metadata** is data about your messages: who you talk to, when, how often, from where, and how long the messages are. Even without reading content, metadata can reveal a lot. Messaging a doctor's office late at night, or a journalist every day, tells its own story.

E2EE protects **content**, not necessarily metadata. When choosing a messenger, ask:

- Does the service know my contact list?
- Does it log who messages whom, and when?
- Does it need my phone number?

Signal and SimpleX are both designed to keep as little metadata as possible. Matrix homeservers keep more by design.

## What E2EE doesn't protect

End-to-end encryption is powerful, but it has limits:

- **Your device:** if someone unlocks your phone, or it has malware, they can read your messages. Use a strong screen lock and keep your phone updated.
- **The other person:** recipients can screenshot, forward or show your messages to anyone.
- **Backups:** cloud backups of your chats may not be end-to-end encrypted. Check your app's backup settings.
- **Notifications:** message previews can appear on your lock screen. Consider hiding message content in notifications.
- **Group membership:** anyone added to a group can read new messages. Check who's in sensitive groups.
- **Bad verification:** if you never compare safety numbers, you might not notice someone impersonating a contact.

:::tip
Turn on **disappearing messages** for sensitive chats. Messages that no longer exist can't be leaked from a lost or seized phone.
:::

## Getting friends to switch

The best messenger is the one your contacts will actually use. Starting with one or two close friends or a family group often works better than trying to move everyone at once.

## See also

- [Threat Modeling](/security/threat-modeling/)
- [Email Privacy](/privacy/email-privacy/)
- [Reducing Your Footprint](/privacy/reducing-your-footprint/)
