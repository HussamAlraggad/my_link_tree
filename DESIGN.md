---
name: Open Channel
description: A warm espresso-and-paper broadcast from the mustached brand character; oversized display type, flat brand palette, illustrated mascot, ledger of live work.
colors:
  espresso: "#201008"
  brown: "#603820"
  tan: "#F0A860"
  gold: "#E89040"
  rust: "#D4552F"
  rust-deep: "#A23A22"
  paper: "#F4F0E8"
  card: "#FBF8F1"
  ink: "#1A1714"
typography:
  display:
    fontFamily: "Bricolage, Arial Black, sans-serif"
    weight: 800
  body:
    fontFamily: "Archivo, system-ui, sans-serif"
    weights: "100–900 variable"
rounded:
  buttons: "999px"
  mascot: "50%"
spacing:
  shell: "1240px max width"
  gutter: "clamp(20px, 4vw, 56px)"
motion:
  easing: "cubic-bezier(0.23, 1, 0.32, 1)"
  entrance: "700–820ms rise / line reveal / drop in"
  ticker: "30s linear loop"
  spark: "24s linear rotation"
  mascot_sip: "9s cycle, blurred opacity crossfade 21–25% / 55–59%"
  mascot_blink: "9s cycle, quick pulses ~12–14% and ~72–74%"
---

## Overview

A single scrolling page in four movements on one brand palette:

1. **Hero (espresso)** — nav, "Open to work" status, two-line Bricolage name, role, lede, two actions, and the mascot inside a card circle with a tan offset shadow and a rotating tan spark.
2. **Ticker (tan)** — marquee of status and discipline phrases with rust diamonds.
3. **Channels (paper)** — oversized row list, Email as the primary espresso row; hover/focus fills brown.
4. **Built & online (espresso)** + **Footer (rust-deep)** — six project ledger entries with index, status, title, description, stack line and tan Visit / outline Code buttons; footer CTA "Got a project? Say hello."

## Palette

| Token | Value | Use |
|---|---|---|
| `--espresso` | `#201008` | hero, work, body ground |
| `--brown` | `#603820` | channel hover, muted text on paper |
| `--tan` | `#F0A860` | buttons, ticker, accents, spark, offset shadow |
| `--gold` | `#E89040` | source tone from the mark (available) |
| `--rust` | `#D4552F` | ticker diamonds, selection |
| `--rust-deep` | `#A23A22` | footer ground |
| `--paper` | `#F4F0E8` | text on dark, channels ground |
| `--card` | `#FBF8F1` | light surface |
| `--ink` | `#1A1714` | borders and text on paper |

Contrast floors: paper/espresso 16.2, ink/paper 15.7, paper/rust-deep 5.84, tan/espresso 9.2, brown/paper 8.87, ink/tan 9.2.

## Mascot

The hero circle (470px max, cream `#FBF6F0`, `overflow: hidden`) holds a 90% square stack of pre-aligned 1024-framed AVIF illustrations:

- `.mascot-rest` — default, always opaque underneath
- `.mascot-sip` — full frame, fades over rest via `sipFrames`
- `.mascot-blink` — cropped eye-band overlay (x 160–880, y 260–470) via `blinkFrames`
- `.mascot-look` (8) — same eye-band crop per direction, loaded on first fine-pointer move, switched by pointer angle with 85ms ease-out opacity fade and angular hysteresis

No alpha masks on frames; the sip frame is opaque so no resting cup shows through. Reduced motion hides all overlays and skips eye tracking.

## Components

- **Buttons** — pill, 48px min height (44px small), tan solid or paper outline on dark, 160ms color transitions, `scale(.97)` on active.
- **Channels** — `.channel` grid (name / handle / arrow); hover and focus fill brown with paper text and tan arrow.
- **Projects** — single-column ledger separated by hairlines; `Visit` tan solid, `Code` paper outline; status dot tan (hollow for prototype).
- **Footer** — rust-deep block, paper text, tan email button, compact meta row with back-to-top.

## Motion

Entrance choreography runs once on load (rise, line-up, mascot drop-in). Ambient loops: ticker, spark rotation, mascot sip/blink, status dot pulse. All animation is CSS transform/opacity; `prefers-reduced-motion` disables everything.

## Responsive

- ≤980px: hero stacks copy above mascot, spark moves to top-right; section heads stack; project actions drop below descriptions.
- ≤640px: nav hides "Work", hero copy scales, channels become two-line rows, buttons keep 46px height, footer email wraps.
- Verified at 320, 390, 768, 1024, 1440 with no horizontal overflow and 44px targets.

## Files

`index.html` (one inline script for eye tracking), `styles.css`, `assets/fonts/` (Bricolage + Archivo subsets), `assets/mark/` (mascot AVIFs), `assets/icons/`, `assets/og.jpg`, `logo/` (brand sources).
