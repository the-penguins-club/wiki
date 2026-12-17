---
title: Email Privacy
description: Block email tracking pixels, use aliases to protect your address, understand encrypted email providers, and learn the limits of PGP email.
sidebar:
  order: 5
---

Email was designed in the 1970s, long before privacy was a concern. Messages usually travel and are stored unencrypted on providers' servers, and marketing emails are full of trackers. You can't fix email completely, but you can make it leak much less. This page covers the most useful steps.

## Tracking pixels and remote images

Many emails, especially newsletters and marketing, contain a **tracking pixel**: a tiny, invisible image with a unique link. When your email app loads it, the sender learns:

- That you opened the email, and when.
- Roughly where you are (from your IP address).
- Sometimes which device and app you use.

Links in emails are often tracked too, through redirect URLs unique to you.

### Turn off remote images

The fix is to stop your email app loading images automatically:

- **Thunderbird** blocks remote content by default. Leave it that way, and only allow images for senders you trust.
- **Web and mobile apps:** look for a setting such as "Ask before displaying external images" or "Block remote content" and turn it on.

Some providers fetch images through their own proxy, which hides your IP address but still tells the sender that you opened the message.

:::tip
Plain-text emails can't carry tracking pixels. Reading in plain-text mode (in Thunderbird: **View → Message Body As → Plain Text**) is the most private option, at the cost of losing formatting.
:::

## Use email aliases

Your email address is a powerful identifier. If you use the same address everywhere, data breaches and data brokers can link all your accounts together, and spam follows you forever.

An **alias** is an extra address that forwards to your real inbox. Use a different alias for each website or service:

- If one alias starts getting spam, you know who leaked or sold it, and you can turn it off.
- Companies can't easily link your accounts using your email.

Ways to get aliases:

- **Plus addressing:** many providers deliver `you+shopname@example.com` to `you@example.com`. It's free and easy, but anyone can remove the `+shopname` part to get your real address.
- **Alias services:** open-source services such as [SimpleLogin](https://simplelogin.io/) and [addy.io](https://addy.io/) generate random aliases and let you reply through them. Both have free tiers and can be self-hosted.
- **Your own domain:** if you own a domain, many providers let you use a "catch-all" or create unlimited addresses on it.

## Encrypted email providers

Some providers encrypt the mail stored in your mailbox so that even they can't read it. Two of the best known:

| | Proton Mail | Tuta (formerly Tutanota) |
| --- | --- | --- |
| Based in | Switzerland | Germany |
| Encryption between users of the same service | Yes, end-to-end | Yes, end-to-end |
| Subject lines encrypted | No | Yes |
| Uses PGP | Yes, can exchange PGP mail with other providers | No, uses its own encryption |
| Open-source apps | Yes | Yes |
| Use in Thunderbird or other desktop clients | Through Proton Mail Bridge (paid plans) | No; uses its own apps |

Both have free tiers. Things to keep in mind:

- Emails to and from people on **other** providers (like Gmail) are only end-to-end encrypted if you use the provider's password-protected message feature or PGP. Otherwise they're encrypted on arrival, which protects stored mail but not the copy on the other side.
- **Metadata** (who you email, when, and from which IP) is still needed to deliver mail and is visible to the provider.
- Your security also depends on your account password and 2FA. See [Passwords and 2FA](/security/passwords-and-2fa/).

## PGP email and its limits

You can encrypt email with **PGP** using any provider. Thunderbird has OpenPGP built in (no extension needed). The basics of keys, fingerprints and signatures are explained in [GPG Basics](/security/gpg-basics/).

PGP email is useful, especially for signing messages and for contacting people who publish a PGP key (such as security teams and journalists). But it has real limits:

- **Metadata isn't encrypted:** sender, recipients, date and, in most setups, the **subject line** are visible.
- **No forward secrecy:** if your private key is ever stolen, every old message encrypted to it can be decrypted.
- **Easy to get wrong:** one person replying without encryption sends the whole conversation, quoted, in plain text.
- **Both sides need it:** your contacts must set up keys too, and you need to verify each other's fingerprints.

For private conversations with people you know, an end-to-end encrypted messenger is usually easier and safer. See [Secure Messaging](/privacy/secure-messaging/).

## Other good habits

- Don't use your main email to sign up for everything. Use aliases or a separate address.
- Unsubscribe from newsletters you don't read, or block them.
- Be suspicious of unexpected attachments and links, even from known senders. Their account may be compromised.
- Turn on 2FA for your email account. Your email can reset the passwords of almost everything else.

## See also

- [GPG Basics](/security/gpg-basics/)
- [Secure Messaging](/privacy/secure-messaging/)
- [Reducing Your Footprint](/privacy/reducing-your-footprint/)
