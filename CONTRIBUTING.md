# Contributing to The Penguins Club Wiki

The wiki at <https://wiki.thepenguins.club> is built with [Astro Starlight](https://starlight.astro.build).
Every page is a Markdown file in this repo. Merging to `main` publishes the site automatically.

## Quick start

You need Node.js 22.12+ and [pnpm](https://pnpm.io) (the repo uses `pnpm-lock.yaml`).

```bash
git clone https://github.com/the-penguins-club/wiki.git
cd wiki
pnpm install
pnpm dev        # http://localhost:4321, reloads as you edit
```

Before opening a PR, run `pnpm build`. If it fails locally, it will fail on deploy too.

## Where things live

| What                        | Where                                   |
| --------------------------- | --------------------------------------- |
| Wiki pages                  | `src/content/docs/<section>/*.md`       |
| Sidebar sections            | `src/config/sidebar.json`               |
| Top navigation + footer     | `src/config/menu.en.json`               |
| Social links                | `src/config/social.json`                |
| Site title, logo            | `src/config/config.json`                |
| Home page                   | `src/content/docs/index.mdx`            |
| Images                      | `src/assets/` (or `public/` for raw files) |

The sections are `linux/`, `security/`, `privacy/` and `foss/`.

## Adding a page

1. Create a file inside one of the section folders, e.g. `src/content/docs/linux/arch-install.md`.
   The URL is the path: `/linux/arch-install/`.
2. Start it with frontmatter:

   ```md
   ---
   title: "Installing Arch Linux"
   description: "One line shown in search results and link previews"
   sidebar:
     order: 3          # position in the sidebar, lower = higher up
     label: "Arch Install"   # optional, defaults to title
   ---

   Your content here. Use `##` for headings; the title is already the `#`.
   ```

3. Run `pnpm dev` and check the page appears in the sidebar.

> **The page must be inside a section folder.** The sidebar is generated from
> `linux/`, `security/`, `privacy/` and `foss/` only. A file placed directly in
> `src/content/docs/` still builds, but nothing links to it. (This is why
> Penguin Thonkers went missing.)

### Adding a new section

Make the folder (e.g. `src/content/docs/hardware/`) and add a group to `src/config/sidebar.json`:

```json
{
  "label": "Hardware",
  "autogenerate": { "directory": "hardware" }
}
```

### Moving or renaming a page

Changing a file's path changes its URL and breaks every link to the old one.
Search the repo for the old URL (`grep -r "/old/path/" src`) and fix the links. Also update
links outside the repo, such as the Rose bot `/save` notes in Telegram.

## Updating existing pages

Edit the Markdown and open a PR. For small edits you can use the pencil icon on GitHub
without cloning anything.

### Penguin Thonkers member list

`src/content/docs/linux/penguin-thonkers.md` holds the member list. To add yourself:

1. Add your entry under **Member Devices** using the template on the page (keep the list alphabetical by Telegram username).
2. Add your `@username` to the **Bot Command** block at the bottom.
3. After merge, an admin re-runs the bot command in the group so `#thonkers` picks up the change.

## Updating site data (JSON config)

These files are plain JSON. A missing comma or trailing comma breaks the build, so run `pnpm build` after editing.

- **Top menu / footer links:** `src/config/menu.en.json`. Each item is `{ "name": "...", "url": "/linux/" }`.
- **Social icons:** `src/config/social.json`. Each item is `{ "icon": "github", "label": "GitHub", "href": "https://..." }`.
- **Sidebar:** `src/config/sidebar.json`. A label can start with an icon, e.g. `"[seti:vite] Getting Started"`.

## Images

Put images next to where you use them, or in `src/assets/`, and reference them with a relative path:

```md
![T480 with the bottom cover off](../../../assets/t480-open.jpg)
```

Always write alt text. Shrink large photos before committing (aim for under 500 KB).

## Publishing

1. Branch off `main`, commit, push, open a PR.
2. Once it's merged, the **Deploy to GitHub Pages** workflow (`.github/workflows/deploy.yml`) builds and
   publishes the site in about a minute. Check the run under the repo's **Actions** tab.
3. If the site doesn't update, open the latest Actions run. A red run means the build failed; the log shows the
   file and line.

## Troubleshooting

| Symptom                                | Cause / fix                                                   |
| -------------------------------------- | ------------------------------------------------------------- |
| Page builds but isn't in the sidebar   | File isn't inside a section folder listed in `sidebar.json`.  |
| Link returns 404                       | URL is the file path; check for a moved/renamed file.         |
| `astro: command not found`             | Run `pnpm install` first (not `npm`/`yarn`).                  |
| `git add` says the path is ignored     | Pull latest `main`; an old `.gitignore` rule caused this.     |
| Build error mentioning frontmatter     | Missing `title`, or YAML indentation is off.                  |
