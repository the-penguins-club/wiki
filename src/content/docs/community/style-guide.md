---
title: Style Guide
description: Conventions for writing and formatting pages on The Penguins Club wiki.
sidebar:
  order: 3
---

Following these conventions keeps the wiki consistent and easy to read. If you're unsure about something, write it how it feels natural and a reviewer will help.

## Voice and tone

- **Write for beginners, respect experts.** Explain jargon the first time you use it, then move on.
- **Be direct.** Use "you" and the imperative: "Run this command", not "One might consider running…".
- **Keep it short.** Short sentences, short paragraphs. Cut filler like "simply", "just" and "obviously". What's obvious to you may not be to the reader.
- **Be neutral about choices.** Explain trade-offs between distros, editors and tools rather than declaring winners. Distro wars belong in the group chat, not the wiki.

## Page structure

- The `title` in the frontmatter is the page heading. **Don't add a `# Heading`** in the body. Start sections at `##`.
- Start with one or two sentences saying what the page covers and who it's for.
- Use **Title Case** for page titles and sentence case for section headings.
- End with a **See also** or **Next steps** list linking related pages.
- Every page needs a one-sentence `description`. It shows in search results.

## Commands and code

- Always put commands in fenced code blocks with a language: ` ```bash `, ` ```ini `, ` ```yaml `, ` ```text `.
- **Don't** prefix commands with `$` or `#`. It breaks copy-paste. Put output in a separate ` ```text ` block.
- Show file paths as the code block title:

  ````md
  ```ini title="/etc/ssh/sshd_config"
  PasswordAuthentication no
  ```
  ````

- Use placeholders in CAPITALS, such as `YOUR-USERNAME` or `SERVER-IP`, and say what to replace them with.
- If commands differ between distros, say which distro, or use tabs in an `.mdx` file:

  ```mdx
  import { Tabs, TabItem } from '@astrojs/starlight/components';

  <Tabs>
    <TabItem label="Debian / Ubuntu">`sudo apt install htop`</TabItem>
    <TabItem label="Fedora">`sudo dnf install htop`</TabItem>
    <TabItem label="Arch">`sudo pacman -S htop`</TabItem>
  </Tabs>
  ```

## Warnings and tips

Use asides to call things out:

```md
:::tip
Helpful shortcut or recommendation.
:::

:::caution[Back up first]
This can delete data if you pick the wrong disk.
:::

:::danger
This will lock you out of your server if done wrong.
:::
```

Anything destructive (`dd`, partitioning, `rm -rf`, firewall or SSH changes on a remote machine) **must** have a `caution` or `danger` aside before the command.

## Links

- Link to other wiki pages with absolute paths and a trailing slash: `[Package Managers](/linux/package-managers/)`.
- Prefer official sources for external links: project documentation, the Arch Wiki, Debian or Fedora docs, the EFF.
- Use descriptive link text, like "see the [Caddy documentation](https://caddyserver.com/docs/)", not "click [here](https://caddyserver.com/docs/)".

## Accuracy

- Test what you write. Mention the distro and version you tested on if behaviour varies.
- Don't invent numbers or statistics. If you cite one, link the source.
- Prefer free and open source tools in recommendations. Mention proprietary ones only when they're the obvious reference point, and say so.

## Images

- Use screenshots sparingly. They go out of date quickly, and text is searchable.
- Always add meaningful alt text.
- Crop to what matters and remove personal information (usernames, IP addresses, hostnames) before uploading.
