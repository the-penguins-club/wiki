---
title: DNS and VPNs
description: What DNS reveals about you, how to encrypt it in Firefox and with systemd-resolved, what VPNs really do, and how they compare to Tor.
sidebar:
  order: 4
---

Even when a website uses HTTPS, parts of your browsing can still be visible to your internet service provider (ISP), your school or employer's network, or anyone on the same public Wi-Fi. This page explains two common fixes, encrypted DNS and VPNs, and is honest about what each one can and can't do.

## What DNS is and what it reveals

**DNS** (Domain Name System) is the internet's phone book. When you visit `example.com`, your computer first asks a DNS server "what's the IP address for example.com?". By default:

- The DNS server is usually your ISP's (or the network's), so they get a list of every site you look up.
- Classic DNS is **not encrypted**, so anyone on the network path can read and even tamper with the requests.

Some ISPs log or sell this data, or use DNS to block sites.

## Encrypted DNS

Encrypted DNS hides your lookups from the local network and your ISP's DNS server. You're trusting the encrypted DNS provider instead, so choose one with a clear privacy policy. Quad9 (run by a Swiss non-profit) and Mullvad offer free encrypted DNS, and many other providers exist.

There are two main protocols:

- **DNS over HTTPS (DoH):** DNS sent inside normal HTTPS traffic. Common in browsers.
- **DNS over TLS (DoT):** DNS sent over a dedicated encrypted connection (port 853). Common at the system level.

### DoH in Firefox

Go to **Settings → Privacy & Security → DNS over HTTPS**, choose **Increased Protection** or **Max Protection**, and pick a provider (or enter a custom one).

- **Increased Protection** falls back to your normal DNS if the secure one fails.
- **Max Protection** never falls back, which is more private but can cause errors on networks that block it.

This only covers Firefox. Other apps on your computer still use the system's DNS.

### DoT for the whole system with systemd-resolved

Fedora and Ubuntu use `systemd-resolved` for DNS by default. (Debian and Arch don't by default; check the ArchWiki's [systemd-resolved](https://wiki.archlinux.org/title/Systemd-resolved) page if you want to set it up there.) Check whether it's active:

```bash
resolvectl status
```

To enable DNS over TLS, create a drop-in configuration file:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudoedit /etc/systemd/resolved.conf.d/dns-over-tls.conf
```

```ini title="/etc/systemd/resolved.conf.d/dns-over-tls.conf"
[Resolve]
DNS=9.9.9.9#dns.quad9.net 149.112.112.112#dns.quad9.net
DNSOverTLS=yes
Domains=~.
```

- `DNS=` lists the servers. The part after `#` is the server's name, which resolved uses to check its TLS certificate.
- `DNSOverTLS=yes` refuses unencrypted DNS. (`opportunistic` would silently fall back to plain DNS.)
- `Domains=~.` makes these servers handle all lookups, instead of the ones your Wi-Fi network hands out.

Apply the change and check it:

```bash
sudo systemctl restart systemd-resolved
resolvectl status
```

The output should list your new servers and show `+DNSOverTLS` in the protocols line.

:::caution
With `DNSOverTLS=yes`, if the network blocks port 853, name lookups will fail completely. Some public Wi-Fi networks also need plain DNS to show their login page ("captive portal"). If you get stuck, temporarily remove the file and restart `systemd-resolved`.
:::

:::note
Encrypted DNS hides your lookups, but the website's IP address is still visible to your ISP, and the site's name is often still visible in the HTTPS connection setup. It's a useful improvement, not invisibility.
:::

## What a VPN does

A **VPN** (Virtual Private Network) creates an encrypted tunnel from your device to a VPN server. All your traffic goes through the tunnel and comes out from the VPN server.

A VPN **does**:

- Hide your browsing from your local network and ISP. They only see that you're connected to a VPN.
- Hide your real IP address from the websites you visit. They see the VPN server's IP.
- Help on untrusted public Wi-Fi.
- Help get around some network-level blocking.

A VPN **does not**:

- Make you anonymous. The VPN provider can see your traffic metadata instead of your ISP. You're moving trust, not removing it.
- Stop tracking by cookies, fingerprinting, or accounts you log in to.
- Protect you from malware, phishing or weak passwords.
- Encrypt traffic beyond the VPN server. From there, it travels like normal traffic.

## Choosing a VPN

If your [threat model](/security/threat-modeling/) calls for one, look for:

- **Independent audits** of the provider's no-logs claims, with published results.
- **Open-source client apps**, ideally with a native Linux client.
- **Modern protocols** such as WireGuard or OpenVPN.
- **Minimal sign-up data**: no real name or email needed is a good sign; some accept anonymous payment methods.
- **A clear, readable privacy policy** and a long, public track record.

:::caution[Be skeptical]
Many "best VPN" review sites earn money from affiliate links, so their rankings aren't neutral. Be very wary of free VPNs: running servers costs money, and some free services have been caught collecting and selling user data.
:::

If you run your own server, you can also set up your own WireGuard VPN to protect yourself on public Wi-Fi. That hides your traffic from the local network, but not your identity: everything comes from your server's IP.

## Tor vs VPN

| | VPN | Tor |
| --- | --- | --- |
| Who can see your traffic and IP together | The VPN provider | No single relay sees both |
| Speed | Usually fast | Slower |
| Cost | Usually paid | Free |
| Works for all apps | Yes | Mainly Tor Browser and Tor-aware apps |
| Best for | Privacy from your ISP and local network; changing your apparent location | Strong anonymity and avoiding censorship |

**Tor** sends your traffic through three volunteer relays, and no single relay knows both who you are and where you're going. It's designed for anonymity; a VPN isn't. The easiest way to use Tor is [Tor Browser](https://www.torproject.org/). See [Browser Privacy](/privacy/browser-privacy/) for more.

## See also

- [Browser Privacy](/privacy/browser-privacy/)
- [Privacy on the Internet](/privacy/)
- [Hardening Linux](/security/hardening-linux/)
