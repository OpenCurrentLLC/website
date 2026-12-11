# OpenCurrent — Static Site (Netlify)

Brochure site for OpenCurrent. Plain HTML and CSS, no build step.

Pages:
- `/` — Home (hero, then the pitch film at `/#film`)
- `/about.html` — History (`#story`), open-source track record, team
- `/contact.html` — Contact (Netlify form)
- `/thanks.html` — Post-submit (noindex)

## Editing
- Each page carries its own header and footer markup; keep them in sync when changing nav or footer links.
- Styles live in `assets/css/styles.css`. Palette and type are set as CSS variables at the top.
- Fonts (Source Serif 4, Source Sans 3) load from Google Fonts; the CSS falls back to Georgia and system sans if they fail.
- Logo: the "two depths" mark (orange ring, light blue layer over a second wave). Primary form is `assets/img/logo.svg`, white lower wave, for navy grounds (`#0d3b5c`): the header and footer. `assets/img/logo-on-light.svg` has a navy lower wave and is only for places that must be white or light. `assets/img/favicon.svg` is the primary form on a navy tile. Colors: ring `#d4802a`, upper layer `#4a90b8`. Share image: `assets/img/og-image.jpg` (1200×630).
- Contact form spam protection: Netlify's built-in reCAPTCHA (the empty `data-netlify-recaptcha` div, filled in at deploy) plus a spam-trap field (`referral`, positioned off-screen by `.field-ref`). Submissions with `referral` filled in are discarded, so keep it out of sight and keep its name in sync with `netlify-honeypot` on the form.
- The site domain is assumed to be `https://opencurrent.us` in canonical/OG tags, `robots.txt`, and `sitemap.xml`. Search and replace if that changes.

## Images
- Hero, banner and station photos are our own, taken by Daniel Duncan and credited in the footer and captions: `station-*` and `banner-weir` in `.jpg` and `.webp`. Location metadata was stripped when they were resized.
- The earlier Unsplash photos (`hero-braided*`, `banner-channels*`, `gorge*`) are no longer used on any page.
- Originals live in `assets/img/possibilities/` (git-ignored). Optimized copies are `hero-braided*`, `banner-channels*`, and `gorge*` in both `.jpg` and `.webp`.
- To regenerate an optimized image: `convert in.jpg -strip -resize 2200x -quality 72 out.jpg && cwebp -q 70 out.jpg -o out.webp`.
- Team headshots are cropped square by CSS; any reasonably tight portrait works.

## Film
- The home page's `#film` section plays the pitch film from `assets/video/data-symphony.mp4` (1080p, silent, 3:30, about 30 MB), with `data-symphony-poster.jpg` as the still shown before play.
- `assets/video/data-symphony.en.vtt` holds the captions. The same lines are the narration script, each timed to be read aloud inside its cue. If a narrated cut replaces the silent one, keep the captions and drop "Silent, with captions" from the note under the player.
- The four chapter buttons under the player take their start and end times (seconds) from `data-start` / `data-end` in `index.html`. Update them, and the cue times, if the film is re-cut.
- To re-encode from a master: `ffmpeg -i master.mp4 -an -c:v libx264 -preset slow -crf 27 -pix_fmt yuv420p -movflags +faststart assets/video/data-symphony.mp4`. Keep the file well under GitHub's 100 MB limit.

## Placeholders left to fill
- Footer "Connect" column: email, LinkedIn, location (commented out in each page).
- Team cards: per-person links (commented out in `about.html`).
- Home page: proof sections for track-record numbers and partner logos (commented skeleton in `index.html`).

## Deploy
Push to GitHub and connect the repo in Netlify. Enable form notifications in Netlify (Forms → contact → Notifications).
