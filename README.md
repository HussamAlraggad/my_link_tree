# Hussam Alraggad — Links

A single-page hub for Hussam Alraggad's channels and six hosted projects. Espresso, paper, tan and rust palette drawn from the brand mark; Bricolage Grotesque display + Archivo body; an illustrated mascot that blinks, looks around and sips Arabic coffee.

**Live:** https://hussamalraggad.github.io/my_link_tree/

## Stack

- Static HTML and CSS, one small inline script for the mascot's eye tracking, and a JSON-LD Person block. No framework, build step, package manager, CDN, or third-party request.
- One self-hosted display font (Bricolage Grotesque subset), one body font (Archivo subset), AVIF mascot frames and favicon.
- No analytics, cookies, tracking pixels or external assets.

## Files

```
index.html                     page structure, metadata, inline eye-tracking script
styles.css                     complete design system
assets/fonts/                  self-hosted font subsets + OFL licences
assets/mark/                   mascot frames (rest, sip, blink) + 8 eye-direction crops
assets/icons/favicon-32.png    tab icon
assets/og.jpg                  1200x630 social preview (not loaded by the page)
logo/                          original 500x500 brand mark sources (not loaded by the page)
```

## Edit the channels

In `index.html`, each channel is an `<a class="channel">` row with a name, handle and arrow. The first row carries `.is-primary` (Email) and stays the preferred action. Keep visible text and any `aria-label` in sync; external links use `target="_blank" rel="me noopener noreferrer"`.

## Edit the projects

Projects are an ordered list in the `Built & online` section. Each `<article class="project">` carries:

- index (`01`–`06`) and status (`Live` or `Prototype`, using `.status.is-live` / `.status.is-proto`)
- title, short description, stack line
- `Visit` link to the live deployment and `Code` link to the repository

Update both links and the description from verified sources. Current projects: Personal Portfolio, School Learning Platform, Maison Fourrure (prototype), OS Geeks Hub, Cravio, Active Farmer.

## Mascot animation

Three aligned frames in `assets/mark/` drive the hero illustration:

- `mascot-rest.avif` — default state, shown at rest and under reduced motion
- `mascot-sip.avif` — cup at the mustache; soft-blurs and crossfades in from 21–25%, holds to 55%, and fades back out by 59% of a 9s loop
- `mascot-blink.avif` — cropped eye-band overlay; blinks briefly at ~12% and ~72%

Eight cropped eye-direction frames (`look-up.avif`, `look-up_right.avif`, …) load lazily on the first fine-pointer move. The inline script maps the pointer angle to one of eight directions with an angular deadband to avoid jitter, crossfades direction changes over 85ms, and resets to centre when the pointer leaves or the window blurs. Touch devices and `prefers-reduced-motion` keep the resting frame.

If a mascot frame is replaced, keep its 1024×1024 framing aligned; the blink and look crops assume the eye band at x 160–880, y 260–470.

## Accessibility

- Semantic `header`, `main`, `footer`, one `h1`, anchored section headings, skip link.
- Visible 3px focus outlines per section; all targets at least 44px.
- Contrast verified on all text/background pairs (paper on espresso 16.2, ink on paper 15.7, paper on rust-deep 5.84, tan on espresso 9.2, brown on paper 8.87).
- `prefers-reduced-motion` disables entrance, ticker, spark, sip, blink and eye tracking.

## Run locally

No build step:

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173/`.

## Deployment

GitHub Pages serves `main` / root at `https://hussamalraggad.github.io/my_link_tree/`. `.nojekyll` keeps files untouched. Canonical, OG/Twitter URLs, JSON-LD, sitemap and robots all use that origin.

GitHub Pages caches files for 10 minutes and the stylesheet URL is stable, so a browser can briefly pair new HTML with an old cached `styles.css`. Whenever `styles.css` changes, bump the `?v=` query on the stylesheet link in `index.html` to the new hash prefix (`sha256sum styles.css`) so the new CSS is fetched immediately.
