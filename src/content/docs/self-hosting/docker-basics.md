---
title: Docker Basics
description: Run self-hosted services in containers with Docker and Docker Compose, including volumes, ports and updates.
sidebar:
  order: 2
---

Most self-hosted software is shipped as a **container image**. Docker is the most common tool for running those containers. This page covers what containers are, how to run one, how to keep its data safe, and how to describe a whole service in a Compose file.

## Containers vs virtual machines

A **virtual machine (VM)** emulates a whole computer and runs a complete operating system, with its own kernel. A **container** is just an isolated group of processes that shares the host's Linux kernel. It contains the app and the libraries it needs, but not a whole OS.

| | Container | Virtual machine |
| --- | --- | --- |
| Starts in | Seconds or less | Tens of seconds or more |
| Size | Usually megabytes to a few hundred MB | Gigabytes |
| Kernel | Shared with the host | Its own |
| Isolation | Good, but weaker than a VM | Strong |
| Good for | Running many small services on one machine | Running a different OS, or strong separation |

An **image** is the read-only template (like a program on disk). A **container** is a running instance of an image (like a running process). Images come from a **registry** such as Docker Hub or GitHub Container Registry.

## Installing Docker

Follow the official instructions for your distro at [docs.docker.com/engine/install](https://docs.docker.com/engine/install/). They add Docker's own package repository, which gives you a current version and the Compose plugin. Then check it works:

```bash
sudo docker run hello-world
```

:::caution[The docker group is root]
The docs suggest adding your user to the `docker` group so you can skip `sudo`. Be aware that anyone in that group can get full root access to the host. Only add accounts you would trust with root.
:::

### Podman: a rootless alternative

[Podman](https://podman.io/) is a FOSS container engine from Red Hat. It is available in the official repositories of Debian, Ubuntu, Fedora and Arch. It does not need a background daemon and can run containers as a normal user ("rootless"), which limits the damage if a container is compromised. Most `docker` commands work the same with `podman`. Rootless containers have some limits, such as not being able to bind to ports below 1024 by default.

## Running a container

```bash
sudo docker run -d --name web -p 8080:80 --restart unless-stopped nginx:stable
```

What each part means:

- `-d`: run in the background ("detached").
- `--name web`: give the container a name, so you can refer to it later.
- `-p 8080:80`: publish a port. Traffic to port **8080 on the host** goes to port **80 inside the container**. The format is always `host:container`.
- `--restart unless-stopped`: start it again after a crash or reboot, unless you stopped it yourself.
- `nginx:stable`: the image name and **tag** (version).

Open `http://your-server-ip:8080` in a browser and you should see the nginx welcome page.

Useful commands:

```bash
sudo docker ps              # list running containers
sudo docker ps -a           # include stopped containers
sudo docker logs -f web     # follow a container's logs (Ctrl+C to stop)
sudo docker exec -it web sh # open a shell inside the container
sudo docker stop web        # stop it
sudo docker rm web          # delete the container (not its image)
sudo docker images          # list downloaded images
```

## Volumes: keeping your data

Containers are meant to be **disposable**. When you delete a container, any files written inside it are gone. To keep data, store it in a **volume** or a **bind mount**:

- A **named volume** is storage managed by Docker: `-v webdata:/usr/share/nginx/html`
- A **bind mount** maps a folder on the host into the container: `-v /srv/web:/usr/share/nginx/html:ro` (`:ro` makes it read-only inside the container)

Bind mounts are easier to find and back up as a beginner, because the files sit in a normal folder you chose. Each image's documentation tells you which paths inside the container hold data.

## Docker Compose

Typing long `docker run` commands gets old fast. **Docker Compose** lets you describe your services in a YAML file and start them with one command. Modern Docker includes Compose v2 as a plugin, run as `docker compose` (with a space). The old `docker-compose` (with a hyphen) command is deprecated.

Make a folder per service, and put a `compose.yaml` file in it (the older name `docker-compose.yml` also works):

```yaml title="/srv/web/compose.yaml"
services:
  web:
    image: nginx:stable
    container_name: web
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
```

This runs nginx and serves whatever HTML files you put in `/srv/web/site`. The port is bound to `127.0.0.1`, so only the server itself can reach it. That is what you want when a [reverse proxy](/self-hosting/reverse-proxy/) on the same machine handles outside traffic. Use `"8080:80"` instead if you want to reach it directly from your network.

:::note
Older guides start Compose files with a `version:` line. Compose v2 ignores it, and you can leave it out.
:::

Common Compose commands, run from the folder with the file:

```bash
sudo docker compose up -d     # create and start everything in the background
sudo docker compose ps        # show status
sudo docker compose logs -f   # follow logs
sudo docker compose down      # stop and remove the containers (volumes are kept)
```

## Updating containers

You do not update software *inside* a container. You download a newer image and recreate the container from it. Your data survives because it lives in a volume.

With Compose:

```bash
sudo docker compose pull      # download newer images
sudo docker compose up -d     # recreate containers whose image changed
sudo docker image prune       # remove old, unused images to free disk space
```

Tips:

- **Read the release notes** before big updates. Major versions sometimes need manual migration steps.
- **Pin versions** you care about (for example `postgres:16` instead of `postgres:latest`) so an update never jumps to a new major version by surprise.
- **Back up first.** See [Backups and Maintenance](/self-hosting/backups-and-maintenance/).
- Only use images from the official project or a publisher you trust. An image can contain anything.

## Docker and firewalls

:::danger[Published ports can bypass ufw]
On many setups, Docker writes its own firewall (iptables/nftables) rules, and ports published with `-p` or `ports:` **are reachable from outside even if ufw or firewalld says they are blocked**. People have exposed databases to the internet this way without knowing.

To stay safe:

- Do not publish ports you do not need. Containers on the same Compose network can talk to each other by service name without any published ports.
- Bind to localhost (`127.0.0.1:8080:80`) for anything that sits behind a reverse proxy.
- Check from **another** machine what is actually reachable, for example with `nmap your-server-ip`.
:::

## See also

- [Reverse Proxy and HTTPS](/self-hosting/reverse-proxy/)
- [Starter Services](/self-hosting/starter-services/)
- [Docker documentation](https://docs.docker.com/)
