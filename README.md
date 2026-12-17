# The Penguins Club Wiki

[![Built with Starlight](https://astro.badg.es/v2/built-with-starlight/tiny.svg)](https://starlight.astro.build)

Source for **[wiki.thepenguins.club](https://wiki.thepenguins.club)**: practical, community-written guides on Linux, security, privacy, FOSS, self-hosting and developer tools from The Penguins Club.

## Contributing

Anyone can help: fix a typo, improve a guide or write a new one. The full guide is on the site:

- **[Contributing to the Wiki](https://wiki.thepenguins.club/community/contributing/)**: three ways to contribute, from a one-click browser edit to working locally.
- **[Style Guide](https://wiki.thepenguins.club/community/style-guide/)**: tone, formatting and conventions.

Not ready to write? [Report a problem or request a page](https://github.com/the-penguins-club/wiki/issues/new/choose).

## Running locally

Requires Node.js 22+ and pnpm.

```bash
corepack enable
pnpm install
pnpm dev       # http://localhost:4321
pnpm build     # production build into dist/
pnpm preview   # serve the built site
```

## Project layout

```text
src/
├── content/
│   ├── docs/                 # ← wiki pages (Markdown / MDX)
│   │   ├── index.mdx         #   home page
│   │   ├── getting-started/
│   │   ├── linux/
│   │   ├── security/
│   │   ├── privacy/
│   │   ├── foss/
│   │   ├── self-hosting/
│   │   ├── dev-tools/
│   │   └── community/
│   ├── sections/             # call-to-action block shown on splash pages
│   └── i18n/                 # UI string translations
├── config/
│   ├── config.json           # site title, logo, header button, footer text
│   ├── sidebar.json          # sidebar sections (one per docs folder)
│   ├── menu.en.json          # header menu and footer links
│   ├── social.json           # social icons in the header
│   └── theme.json            # colors and fonts
├── components/               # theme components (DocKit / Starlight overrides)
├── pages/admin.html          # Decap CMS entry point (/admin/)
└── assets/                   # images
public/admin/config.yml       # Decap CMS configuration
```

The sidebar is generated from the folders in `src/content/docs/`. A new page appears automatically. A new **section** (folder) also needs an entry in `src/config/sidebar.json`, and probably in `src/config/menu.en.json`.

## Deployment

Pushing to `main` builds the site and deploys it to GitHub Pages via `.github/workflows/deploy.yml`. The custom domain is set by `public/CNAME`.

## Web editor (Decap CMS)

`/admin/` hosts a [Decap CMS](https://decapcms.org/) editor configured in `public/admin/config.yml`. Edits are saved as pull requests (editorial workflow). The GitHub backend needs an external OAuth provider to log in. See the note at the top of that file. Until one is set up, use the **Edit page** links on each page.

## Credits

Built with [Astro Starlight](https://starlight.astro.build) and the [DocKit](https://themefisher.com) theme by Themefisher (MIT, see `LICENSE`).
