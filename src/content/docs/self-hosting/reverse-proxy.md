---
title: Reverse Proxy and HTTPS
description: Use Caddy as a reverse proxy with automatic HTTPS, set up DNS records, and keep admin panels off the public internet.
sidebar:
  order: 3
---

Once you run more than one service, you need a way to reach each one by name, over HTTPS, without remembering port numbers. A **reverse proxy** does that. This page uses [Caddy](https://caddyserver.com/), a FOSS web server that gets HTTPS certificates for you automatically.

## What a reverse proxy does

A reverse proxy sits in front of your services and receives all incoming web traffic on the standard ports, 80 (HTTP) and 443 (HTTPS). It looks at which name was requested and forwards the request to the right service:

```text
                       ┌─► cloud.example.com  ─► Nextcloud  (127.0.0.1:8080)
Internet ─► Caddy :443 ┤
                       └─► status.example.com ─► Uptime Kuma (127.0.0.1:3001)
```

Benefits:

- **One place for HTTPS.** The proxy handles certificates and encryption. The services behind it can speak plain HTTP on localhost.
- **Nice names** instead of `http://203.0.113.10:8080`.
- **Fewer open ports.** Only 80 and 443 need to be reachable. Every service stays bound to `127.0.0.1`.
- **One place for access rules**, such as limiting a site to your home network.

Other popular reverse proxies are nginx, Traefik and HAProxy. Caddy is used here because its config is short and HTTPS works out of the box.

## Step 1: point DNS at your server

You need a domain name. In your domain's DNS settings, create records that point each name at your server's **public** IP address:

| Type | Name | Value |
| --- | --- | --- |
| `A` | `cloud` | Your public IPv4 address, e.g. `203.0.113.10` |
| `A` | `status` | The same address |
| `AAAA` | `cloud` | Your public IPv6 address, if you have one |

`A` records hold IPv4 addresses; `AAAA` records hold IPv6 addresses. Many people add a single wildcard record (`*`) instead of one record per name. DNS changes can take from a few minutes to a few hours to spread. Check with:

```bash
dig +short cloud.example.com
```

`dig` is in the `dnsutils` package on Debian/Ubuntu, `bind-utils` on Fedora and `bind` on Arch.

If your home IP address changes from time to time, use a **dynamic DNS** service or your DNS provider's API to update the record automatically.

## Step 2: open ports 80 and 443

For Caddy to get a certificate from Let's Encrypt and serve your sites, ports **80 and 443** must be reachable from the internet:

- **At home:** forward ports 80 and 443 (TCP) on your router to the server. Check that your ISP allows this; see the notes in [Self-Hosting](/self-hosting/).
- **On the server's firewall**, for example with ufw:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 443/udp   # optional: HTTP/3
```

## Step 3: install and configure Caddy

Install Caddy by following [caddyserver.com/docs/install](https://caddyserver.com/docs/install). Caddy is also packaged in the official Fedora and Arch repositories. The packages run Caddy as a systemd service that reads `/etc/caddy/Caddyfile`.

Replace the contents of the Caddyfile with your sites:

```text title="/etc/caddy/Caddyfile"
cloud.example.com {
    reverse_proxy 127.0.0.1:8080
}

status.example.com {
    reverse_proxy 127.0.0.1:3001
}
```

That is the whole config. Because each site block starts with a real domain name, Caddy automatically:

- gets a free certificate from Let's Encrypt (or ZeroSSL) and renews it before it expires,
- redirects HTTP to HTTPS.

Check the file and reload Caddy:

```bash
caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

If a certificate fails, look at the logs with `journalctl -u caddy`. The usual causes are DNS not pointing at the server yet, or port 80/443 being blocked.

:::caution[Let's Encrypt rate limits]
Let's Encrypt limits how many certificates you can request for a domain in a given time. If something is wrong, fix DNS and ports first instead of reloading over and over.
:::

Some apps need extra settings to work behind a proxy, for example a "trusted proxies" or "overwrite protocol" option. Check each app's documentation for a "reverse proxy" section.

## Keep admin panels off the public internet

Not everything should be public. Router pages, Pi-hole, Portainer, database tools and other admin interfaces are attractive targets. If one of them has a weak password or an unpatched bug, an attacker gets control of your whole setup.

**The best option is to not expose them at all.** Reach them over a private VPN instead (see below).

If you must route an admin page through Caddy, at least limit who can reach it. This example only allows addresses from a typical home network, and answers everyone else with "403 Forbidden":

```text title="/etc/caddy/Caddyfile"
admin.example.com {
    @outside not remote_ip 192.168.0.0/16
    respond @outside 403
    reverse_proxy 127.0.0.1:9000
}
```

Adjust the range to match your own network (some routers use `10.0.0.0/8` or `172.16.0.0/12`). Keep strong, unique passwords and two-factor authentication on every admin page anyway.

## Private access with a VPN

A VPN lets your own devices reach your server as if they were at home, from anywhere, **without opening any ports** to the public. This is the safest way to use services that only you and your family need.

- **[WireGuard](https://www.wireguard.com/)** is a fast, modern, FOSS VPN built into the Linux kernel. You set up the keys and config yourself, and it needs one UDP port open on the server.
- **[Tailscale](https://tailscale.com/)** builds a private network on top of WireGuard and handles keys and NAT for you, so it usually works even behind CGNAT. Its clients are open source but its coordination service is proprietary. **[Headscale](https://github.com/juanfont/headscale)** is a FOSS, self-hosted replacement for that coordination service.

A common beginner setup: public services (if any) go through Caddy, and everything else is only reachable over WireGuard or Tailscale.

## See also

- [Docker Basics](/self-hosting/docker-basics/)
- [Starter Services](/self-hosting/starter-services/)
- [Caddy documentation](https://caddyserver.com/docs/)
