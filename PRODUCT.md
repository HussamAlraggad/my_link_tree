# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Recruiters and hiring managers, freelance clients, peers in the dev and design community, and anyone who receives Hussam's link in a bio, message, QR code or card. Most arrive on a phone and decide in seconds whether to reach out or explore the work.

## Product Purpose

A single-page hub that opens with Hussam Alraggad's identity and public channels, then lets visitors explore six live builds. Success means a visitor emails, follows a profile, or opens a project without friction and comes away with a clear sense of the person and the craft.

## Positioning

Software engineering first, with research depth and front-end craft. The page is itself proof of craft: small, fast, accessible, hand-built, with a custom illustrated mascot that brings the brand's incognito character to life.

## Operating Context

- Opened from social bios, messages, QR codes and phone home screens, often on mobile data.
- First paint must be fast; the contact sheet is the top priority.
- Visitors may scroll to browse projects or jump straight to a channel.
- Deployed as a static GitHub Pages project site at `hussamalraggad.github.io/my_link_tree/`.

## Capabilities and Constraints

- Static HTML and CSS plus JSON-LD metadata; no framework, build step, package manager, CDN or third-party request.
- One small inline script (about 2.1 KB) provides hero eye tracking; without JavaScript the page and resting mascot work identically.
- First load is under 100 KB transferred (about 90 KB gzipped): HTML, CSS, two font subsets, three mascot frames, favicon. Eight eye-direction crops (about 58 KB total) load only after the first fine-pointer move.
- Six channels: Email, GitHub, LinkedIn, Dribbble, Behance, Instagram.
- Six hosted projects with verified links and honest status labels: five Live, one Prototype (Maison Fourrure).
- No analytics, cookies, tracking pixels or third-party requests.
- No invented employers, metrics, testimonials, client logos or credentials.

## Brand Commitments

- Palette comes from the colored character mark and README: espresso `#201008`, brown `#603820`, tan `#F0A860`, gold `#E89040`, rust `#D4552F`, rust-deep `#A23A22`, paper `#F4F0E8`, card `#FBF8F1`, ink `#1A1714`.
- The mustache, glasses and nose character is the enduring mark. The illustrated mascot extends it with eyes and a handleless Arabic coffee finjan; the original mark remains in `logo/` as source.
- Display face: Bricolage Grotesque ExtraBold (article titles, headings, name). Body and interface: Archivo.
- Voice: direct, precise, quietly funny. Open to work, research collaborations and engineering work.

## Product Principles

1. Speed is part of the brand: content visible at rest, motion enhances.
2. Contact first, work second: channels are the first action; projects live below.
3. One coherent brand world: palette, type, mascot and voice all come from the same character.
4. Accessible by default: keyboard, contrast, reduced motion, meaningful without JavaScript.
5. Maintainable by hand in two code files plus assets.
