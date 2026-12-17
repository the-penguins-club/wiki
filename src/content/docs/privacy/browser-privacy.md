---
title: Browser Privacy
description: Harden Firefox, block trackers with uBlock Origin, understand Tor Browser and Mullvad Browser, and learn the limits of private windows and fingerprinting.
sidebar:
  order: 2
---

Your web browser is the program that talks to the most strangers on your behalf. Every site you visit can load scripts and trackers from dozens of other companies. This page shows how to cut most of that down with a few settings and one extension, and when to reach for a specialised privacy browser.

## Start with Firefox

Firefox is free and open source, made by a non-profit-owned organisation (Mozilla), and comes preinstalled on many Linux distros. It's not the only option, but it's a good, widely supported base for privacy. These settings are all in **Settings → Privacy & Security**.

### Enhanced Tracking Protection: Strict

Firefox blocks known trackers by default. Setting **Enhanced Tracking Protection** to **Strict** also blocks tracking content and more cross-site trackers.

Strict mode occasionally breaks a site (for example, an embedded video or a login button). If that happens, click the shield icon in the address bar and turn protection off **for that site only**.

Firefox also isolates cookies per website by default (**Total Cookie Protection**), so a tracker's cookie on one site can't be read on another.

### HTTPS-Only Mode

HTTPS encrypts the connection between your browser and the website, so others on the network can't read or change what you send. Turn on **HTTPS-Only Mode** in all windows. Firefox will then upgrade connections to HTTPS and warn you before loading any page that doesn't support it.

### Other useful settings

- **Cookies and Site Data:** "Delete cookies and site data when Firefox is closed" logs you out of everything each time, but removes leftover tracking. You can add exceptions for sites you want to stay logged in to.
- **Website Privacy Preferences:** turn on "Tell websites not to sell or share my data" (Global Privacy Control). In some regions this has legal weight.
- **Firefox Data Collection and Use:** turn off the options you don't want to send to Mozilla.
- **Search:** under **Settings → Search**, you can pick a more privacy-focused default search engine, such as DuckDuckGo.

:::tip[Going further]
Advanced users can look at the [arkenfox user.js](https://github.com/arkenfox/user.js) project, a well-documented set of hardened Firefox settings. Read its wiki first: it changes a lot and some sites may break.
:::

## Install uBlock Origin

[uBlock Origin](https://github.com/gorhill/uBlock) is a free, open-source content blocker. It blocks ads, trackers and malicious domains using filter lists, and also makes pages load faster.

- Install it from Firefox's official add-ons site (addons.mozilla.org). Watch out for copycats with similar names.
- The default settings are good. You don't need to stack several ad blockers; they can conflict and make your browser more unusual (see fingerprinting below).

:::note
Chrome and most Chromium-based browsers no longer support the full uBlock Origin extension because of Google's "Manifest V3" changes. A reduced version, uBlock Origin Lite, is available there. Firefox still supports the full version.
:::

Be careful with extensions in general. Each one you install can potentially see the pages you visit. Install only the few you need, from developers you trust.

## Private windows: what they do and don't do

A private window (Firefox's "Private Browsing", Chrome's "Incognito") **does**:

- Not save your history, cookies or form data after you close it.
- Start without your normal cookies, so you aren't logged in to your usual accounts.

It **does not**:

- Hide your IP address from websites.
- Hide your browsing from your internet provider, school or employer network.
- Stop sites from tracking you during the session, especially if you log in.
- Protect you from malware or fingerprinting.

Private windows are good for keeping things off a shared computer, not for being anonymous.

## Fingerprinting

**Browser fingerprinting** identifies you without cookies. A site collects many small details: your screen size, time zone, language, installed fonts, graphics card, browser version and more. Together, they are often unique enough to recognise you across sites and visits, even after you clear cookies.

Fingerprinting is hard to block completely. There are two main approaches:

- **Blocking known fingerprinting scripts:** Firefox's Strict mode does this.
- **Making everyone look the same:** browsers like Tor Browser and Mullvad Browser give all their users identical-looking fingerprints, so you blend into the crowd.

Ironically, heavy customisation (many extensions, unusual settings) can make your browser *more* unique. You can see how your browser looks to trackers with the EFF's [Cover Your Tracks](https://coveryourtracks.eff.org/) test.

## Tor Browser

[Tor Browser](https://www.torproject.org/) is a modified Firefox that sends your traffic through the **Tor network**: three volunteer-run relays, each of which only knows part of the path. Websites see the exit relay's IP address, not yours, and your internet provider only sees that you are using Tor.

Use it when you need strong anonymity or to get around censorship. Expect it to be slower than normal browsing, and some sites block or add CAPTCHAs for Tor users. Don't log in to your personal accounts in Tor Browser if you want to stay anonymous, and don't install extra extensions.

## Mullvad Browser

[Mullvad Browser](https://mullvad.net/en/browser) was developed by the Tor Project together with Mullvad VPN. It has Tor Browser's anti-fingerprinting protections but **does not** use the Tor network. It's designed to be used with a trustworthy VPN (any VPN, not only Mullvad's) or on its own for everyday browsing with strong anti-tracking defaults.

## Which should I use?

| Need | Suggestion |
| --- | --- |
| Everyday browsing with less tracking | Firefox with Strict mode, HTTPS-Only and uBlock Origin |
| Stronger anti-fingerprinting, normal speed | Mullvad Browser |
| Hiding your IP and location, or avoiding censorship | Tor Browser |
| Keeping a shared computer free of your history | A private window |

## See also

- [DNS and VPNs](/privacy/dns-and-vpns/)
- [Reducing Your Footprint](/privacy/reducing-your-footprint/)
- [Threat Modeling](/security/threat-modeling/)
