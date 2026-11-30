# Escape Velocity Game Tech — website

```
ironveil-site/
├── index.html      ← the homepage (design and code)
├── content.txt     ← ALL the homepage text, links and emails: edit this file
├── 404.html        ← "page not found" page (shown automatically by GitHub Pages)
├── fonts/          ← the site's fonts, stored locally
└── images/         ← logos, key art and screenshots
```

## Editing text and links → `content.txt`

All the wording on the homepage lives in **`content.txt`**, along with every link, email and trailer ID. That covers game names, pitches, features, facts, studio text, founders, news, job roles and emails. Open it in any text editor, change the text after the `=` sign, save, and refresh the browser.

- Instructions are at the top of `content.txt`. Lines starting with `#` are notes and are ignored. Lines marked `TODO` are things still to confirm.
- **Lists:** `feature =`, `paragraph =`, `founder =`, `card =` and `role =` lines can be repeated. Add a line to add an item, delete one to remove it. Separate the parts with `|`.
- **Empty means hidden:** a link, email or trailer ID that's left empty (or set to TBA) hides its button. That way the site never shows buttons that go nowhere. Whole sections hide themselves until they have something in them:
  - **News** appears once there's a `card =` line.
  - **Careers** appears once there's a `role =` line or a careers email.
  - **Contact** appears once at least one email or the press-kit link is filled in.
- **Trailers:** put the YouTube video ID (the part after `v=`) in `trailer_youtube =` and a Trailer button appears.

⚠️ **Open the site with Live Server (below), not by double-clicking.** Browsers don't let a page opened by double-clicking read `content.txt`. In that case you'll see an orange warning and fallback text. Live Server and GitHub Pages both work fine.

## Image file names

Put files in `images/` with **exactly** these names (lowercase, extension included). Missing files are simply left out of the page.

| File name | What it is | Where it shows |
|---|---|---|
| `logo-mark.png`, `logo-white.png` | Logos, light on transparent | nav bar, browser tab, footer |
| `tank-hero.jpg` | Steel Curtain key art (~2400px wide) | hero (left), first image in the game's gallery |
| `scifi-hero.jpg` | Hyperborea key art (~2400px wide) | hero (right), first image in the game's gallery |
| `tank-1.jpg`, `tank-2.jpg` | Steel Curtain screenshots (16:9) | game gallery |
| `scifi-1.jpg`, `scifi-2.jpg` | Hyperborea screenshots (16:9) | game gallery |
| `tank-3.jpg`, `scifi-3.jpg` | News pictures (16:9) | news cards |
| `team.jpg` | Team photo (wide) | Studio section, studio news cards |
| `share.jpg` | 1200×630 preview image | shown when the link is shared on WhatsApp, Discord, LinkedIn etc. |
| `logo.png` | Original black-on-white logo | not used on the page; kept as the source |

**Keep images light.** Resize large images to about 2400px wide before adding them. The two hero images were reduced from 11 MB to 0.7 MB this way with no visible difference. On a Mac you can do it in Preview with *Tools → Adjust Size*.

## Launch checklist (when connecting your domain)
1. In `index.html`, near the top, change `images/share.jpg` in the `og:image` and `twitter:image` tags to the full address, e.g. `https://www.yourdomain.com/images/share.jpg`, and add an `og:url` tag. The comment there shows how.
2. Fill in the emails and links in `content.txt`.
3. Decide whether you need a privacy page. The site has no forms, cookies or analytics, and the fonts are stored locally, so it collects no personal data as it stands. If you add a newsletter or analytics later, add a privacy page and set `privacy_url` in `content.txt`.

## Other notes
- Colours are set at the top of `index.html` under `:root`: `--tank` (amber, game 1) and `--scifi` (cyan, game 2).
- The search-result text and link-preview text are in the `<meta>` tags at the top of `index.html`, not in `content.txt`, because search engines and chat apps don't run the page's JavaScript.
- Fonts (Chakra Petch, Inter, IBM Plex Mono) are in `fonts/` under the SIL Open Font License. They're stored locally so visitors' browsers don't contact Google. That's faster, and it avoids an EU privacy (GDPR) issue.

## Run it in VS Code
1. **File → Open Folder…** and choose this folder.
2. Install the **Live Server** extension by Ritwick Dey.
3. Right-click `index.html` and choose **Open with Live Server**. The page reloads every time you save, including when you save `content.txt`.
