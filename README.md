# Escape Velocity Game Tech — website

```
ironveil-site/
├── index.html          ← the homepage (Split Front design), opens by default
├── content.txt         ← ALL the homepage text and links: edit this file
├── monolith.html       ← alternative design (tabs at the top), kept for reference
├── designs.html        ← small page linking to both designs
└── images/             ← put your images here
```

## Image file names

Put your files in the `images` folder with **exactly** these names. The names are lowercase and must match exactly, extension included. If a file is missing, the page shows a built-in placeholder for it.

| File name | What it is | Where it shows | Size |
|---|---|---|---|
| `logo-mark.png` | EV circle mark, light on transparent | nav bar, browser tab icon | ✅ already made |
| `logo-white.png` | Full logo lockup, light on transparent | footer | ✅ already made |
| `logo.png` | Original black-on-white logo | not used on the site, kept as the source file | — |
| `tank-hero.jpg` | Tank game key art | hero (left half), first image in the tank gallery | 1920×1080 or larger |
| `scifi-hero.jpg` | Sci-fi key art | hero (right half), first image in the sci-fi gallery | 1920×1080 or larger |
| `tank-1.jpg`, `tank-2.jpg` | Tank screenshots | Steel Meridian gallery | 16:9 |
| `scifi-1.jpg`, `scifi-2.jpg` | Sci-fi screenshots | Nova Expanse gallery | 16:9 |
| `tank-3.jpg` | Tank screenshot | news card 1 | 16:9 |
| `scifi-3.jpg` | Sci-fi screenshot | news card 2 | 16:9 |
| `team.jpg` | Team / studio photo | Studio section, news card 3 | 4:3 or 16:9 |

`logo-white.png` and `logo-mark.png` were generated from `logo.png`: the white background was made transparent and the ink was recoloured light. If you get an official transparent logo, save it over those two files.

**Using a different file type?** If your image is `.png` or `.webp` rather than `.jpg`, either convert it or change the matching `src="images/..."` in the HTML (search the file for the name).

## Editing text and links → `content.txt`

All the wording on the homepage (game names, pitches, features, facts, news cards, studio text, job roles, emails), plus every link and the trailer IDs, lives in **`content.txt`**. Open it in any text editor, change the text after the `=` sign, save, and refresh the browser.

- Instructions are at the top of `content.txt`. Lines starting with `#` are notes and are ignored.
- **Lists:** `feature =`, `paragraph =`, `card =` and `role =` lines can be repeated. Add a line to add an item, delete one to remove it. Separate the parts with `|`.
- **Trailers:** put the YouTube video ID (the part after `v=`) in `trailer_youtube =`. While it's empty, the popup shows "Trailer coming soon".
- **Links:** write full addresses (`https://...`). Outside links open in a new tab.
- If a line is missing, the page uses the placeholder text built into `index.html`.

⚠️ **Open the site with Live Server (below), not by double-clicking.** Browsers don't let a page opened by double-clicking read `content.txt`. In that case you'll see an orange warning and placeholder text. Live Server and any real web host work fine.

## Other notes

- Colours are set at the top of `index.html` under `:root`: `--tank` (amber) and `--scifi` (cyan).
- The newsletter form only shows "Subscribed ✓" for now. It needs connecting to a mailing list service (Mailchimp, Buttondown, etc.) before launch.
- Fonts load from Google Fonts, so you need an internet connection for the exact typefaces.
- `monolith.html` (the alternative design) does not read `content.txt`. Its text is still edited directly in the HTML.

## Run it in VS Code

1. **File → Open Folder…** and choose the `ironveil-site` folder.
2. Install the **Live Server** extension by Ritwick Dey.
3. Right-click `index.html` and choose **Open with Live Server**. The page reloads every time you save.

Don't double-click `index.html`: the text in `content.txt` won't load that way (see above).
