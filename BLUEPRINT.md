# Site Blueprint

A combined design blueprint for your personal site, built from two sources:

| Source | Contribution |
|---|---|
| **marc3d.dev** | Visual design: dark Catppuccin-Mocha palette, Orbitron font, animated WebGL noise background, nav header, project cards, 88x31 hover effects |
| **tufo.dev** | Page structure: sectioned homepage (title, whoami, interests, opinions, contact), 88x31 button wall grouped by `<hr>`, pink accent, "freaky mode" easter egg |

All personal information from both sources (names, pronouns, handles, emails,
opinions, socials, webrings, personal buttons) has been removed. Everything
below is structure and style only, ready for you to fill in.

## Design DNA

- **Vibe:** dark retro-futuristic old-web. A modern dark theme (Orbitron +
  Catppuccin Mocha) wrapped around a classic 88x31-button homepage.
- **Font:** `Orbitron` (Google Fonts, weights 300-600), `monospace` fallback.
- **Palette** (Catppuccin Mocha base from marc3d, Rosé Pine pink from tufo):

  | Token | Value | Use |
  |---|---|---|
  | `--bg` | `#181825` | page background |
  | `--element` | `#11111b` | cards, code chips |
  | `--text` | `#cdd6f4` | main text |
  | `--text-secondary` | `#bac2de` | taglines, secondary text |
  | `--line` | `#6c7086` | hr rules, borders |
  | `--accent` | `#89b4fa` | primary blue (links, tags) |
  | `--accent-deep` | `#1e3a8a` | dark navy (borders, buttons, code chips) |
  | `--accent-hover` | `#60a5fa` | hover blue |
  | `--pink` | `#eb6f92` | tufo accent (system specs highlight, easter egg) |
  | `--green` | `#34d399` | project status pill |

- **Background:** your wallpaper (`media/wallpaper.jpg`, 1920x1200, ~300 KB)
  as a fixed cover background with a dark scrim for text readability, plus
  marc3d's animated warped-fBm-noise shader canvas on top at 35% opacity
  (`js/background.js`, ~5 KB) so both show through. If WebGL is
  unavailable the wallpaper still renders. Falls back to a plain dark
  background.

## Page structure

### 1. index.html (home)

Combines marc3d's layout shell with tufo's sectioned homepage:

1. **Header / nav** (marc3d) — `flex` nav, 2rem gap, links like `/home` and
   `/projects`, hover `#60a5fa`.
2. **Title block** (tufo) — big `h1` greeting (`welcome to my corner :3` style)
   plus a secondary-color tagline.
3. **whoami:** (tufo) — short intro paragraph + bullet list (name, pronouns,
   skills, os, ...). Pronouns render in a styled `code` chip (marc3d).
4. **my interests:** (tufo) — plain bullet list.
5. **opinions i have:** (tufo) — plain bullet list.
6. **contact:** (tufo content, marc3d style) — discord / github / email lines
   with `<strong>` labels (marc3d marks contact labels bold).
7. **buttons and stuff:** (tufo) — 88x31 button wall in three groups
   (general / people i know / me), separated by `<hr>` rules; each button is
   an `<a><img></a>` at 88px max. Hover behavior from marc3d: `scale(1.05)`,
   `brightness(1.1)`.
8. **system specs** — neofetch-style block: Tux ASCII art in a bordered
   terminal box plus a spec list (OS / RAM / storage / CPU).
9. **Footer** (tufo old css) — right-aligned, small, 50% opacity. Optional
   `freaky mode` checkbox (tufo's gradient-overlay easter egg).

### 2. projects/index.html (from marc3d)

- Nav back link to `/`.
- `h1` page title.
- Project cards in a single-column grid (`2.5rem` gaps):
  - 16:9 image container (`padding-top: 56.25%`).
  - Title + status pill (`--green`, uppercase, letter-spacing).
  - Description paragraph.
  - Tag pills (`--accent-hover` text, translucent blue border).
  - Link buttons: outlined + `.primary` (filled navy).
  - Card: translucent `rgba(24,24,37,.4)` bg, `1px solid --accent-deep`
    border, 8px radius, `backdrop-filter: blur(8px)`.
  - Title glows (`text-shadow`) on card hover.

### 3. 404.html (from marc3d)

Standalone centered page, matching the site theme.

## Interaction details (from marc3d)

- Links: `--accent-deep`, no underline; hover: opacity 0.7 + underline.
- Nav links hover `--accent-hover`.
- Buttons row hover: `transform: scale(1.05)`, `opacity: 0.85`,
  `img { filter: brightness(1.1) }`.
- Responsive breakpoint `600px`: smaller body padding, `h1` 1.75rem, `h2`
  1.25rem.

## Server footprint (lighttpd, ~a few MB budget)

Total site weight today: **~690 KB** (~600 KB of it is images; ~8 KB
gzipped for everything else). The wallpaper downloads as webp
(`media/wallpaper.webp`, 163 KB, or a 45 KB mobile variant under 600px)
with a jpg fallback for old browsers. Per-load bytes are what matter:

- **No three.js.** The animated background is a plain-WebGL port of the
  shader (`js/background.js`, ~5 KB) instead of the ~600 KB three.js bundle
  the original site used.
- **Two image assets:** `media/wallpaper.webp` (1920x1200, 163 KB;
  `wallpaper-mobile.webp` 45 KB for phones) + `media/avatar.jpg` (1.6 KB),
  plus ~510 KB of 88x31 buttons (the heaviest badge is now
  `Webpage_icon-powered_by_linux.svg.webp`, since downscaled from 3840px to
  352px, 168 KB → 6 KB; everything else is under 21 KB each). Project cards
  use a zero-byte CSS gradient placeholder.
- **One external resource:** the Google Fonts `@import` in `css/style.css`.
  It is loaded from Google's CDN, so it costs your server nothing. If you
  want zero external deps, delete the `@import` line and the font falls
  back to `monospace`.
- **`lighttpd.conf`** included: on-the-fly gzip (mod_compress, ~70% smaller
  responses), 7-day caching for `css|js|images`, no-store for HTML, no
  directory listing, and security headers. Point `server.document-root` at
  your site directory.
- Optional, if you ever need to shave requests: inline `css/style.css` into
  a `<style>` tag and `js/background.js` into a `<script>` tag (or move
  `background.js` to the end of the body) and drop both files from the
  server.

## Files

```
site/
├── BLUEPRINT.md          # this file
├── lighttpd.conf         # compression, caching, headers
├── index.html            # home: title / whoami / interests / opinions / contact / specs / buttons
├── projects/
│   └── index.html        # project cards
├── 404.html              # standalone centered 404
├── robots.txt            # blocks all crawlers except /scrapers.txt
├── scrapers.txt          # what this site is, for the curious/scrapers
├── css/
│   └── style.css         # combined stylesheet
├── js/
│   └── background.js     # plain-WebGL port of the fBm noise shader (no three.js needed)
└── media/
    ├── avatar.jpg        # 64x64, circular crop next to the h1
    └── wallpaper.jpg     # 1920x1200 cover background, dark scrim overlaid
```

## Fill-in checklist (all content is placeholder)

- [ ] Replace `[your name]`, `[your pronouns]`, `[your os]`, `[your skills]` in the whoami list
- [ ] Write your intro paragraph and your interest / opinion bullets
- [ ] Add your discord / github / email in contact
- [x] Drop your 88x31 buttons into `media/` and uncomment the wall entries
- [x] Point the webring links at your webring or delete the section (deleted)
- [ ] Fill the project cards in `projects/` (title, status, description, tags, links)
- [ ] Deploy: copy the site dir to the server, set `server.document-root` in `lighttpd.conf`
