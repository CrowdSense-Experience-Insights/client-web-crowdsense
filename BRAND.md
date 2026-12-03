<!-- Copy of the central CrowdSense brand guide. Change the central copy, not this file; edits here are overwritten. -->
# CrowdSense brand guide

CrowdSense is the sensing product in the Artefact Group family. It tells an organiser how many people are on site, never who. The public face is crowdsense.events: white and lavender bands, pure blue, Bricolage Grotesque and Karla, 15px corners, hairlines and a blue-to-orange gradient glow. Operator consoles are a separate dark palette. Footers and emails say "Powered by Artefact Group"; sign-in screens say "Powered by CrowdSense · An Artefact Group company". The logo is the three-bar mark from the website. Where sources disagreed, the answer was settled on 3 Dec 2026.

## Identity

- Name: **CrowdSense**. Product surfaces add a role word: CrowdSense Core, CrowdSense Responder, CrowdSense Unit. Public surfaces name the product, never the upstream project it was forked from.
- Owner line: "Powered by Artefact Group" in footers and emails. Sign-in screens (Core, Responder, Unit) say "Powered by CrowdSense · An Artefact Group company".
- Logo: the crowdsense.events wordmark. Three rounded vertical bars (blue, orange, blue, in that order, outer two shorter, middle tallest) plus "CrowdSense" in a bold geometric sans. Bar colours `#1070FF` / `#FFA266` / `#1070FF`. Never redraw or recolour it.
  - `crowdsense-mark.svg`: the bars on a transparent ground (viewBox `4.5 7 19.5 22.5`).
  - `crowdsense-lockup.svg`: bars plus outlined wordmark glyphs (viewBox `4.5 6 135 24`). Wordmark fill is `currentColor`, so it follows the surface's text colour.
- Logo slots:
  - SVG favicons and the Safari `mask-icon` use the transparent mark (`mask-icon` colour `#1070FF`).
  - Raster app icons (PWA 192/512, apple-touch, maskable, Tauri) use the tile.
  - Browser favicons at 48px and below (`favicon.ico`, 16/32px PNGs) are the mark on transparent. The tile reads as a blob at 16px.
  - In-page logo slots take the mark or the lockup, theme-aware. Never the tile. Never a text-only "Crowd<span>Sense</span>" where an SVG logo slot exists.
  - Plain text page titles stay text.
- Clear space: at least 1x the height of the mark on every side. Put the logo in a container on busy backgrounds.
- Website product names (current): Sense Nodes, Vision Nodes, The Control Room, Companion App, Off-Grid Communications, Digital Signage. "Optic Nodes" is the old name; do not use it.

## Lines and taglines

- Live website hero: "Know what your crowd is doing. Right now."
- Footer description: "Live crowd analytics from next-gen Sense Nodes and the cameras you already own. Anonymous by design. Works off-grid."
- Artefact endorsement tagline (when it appears): "Experience. Engagement. Production." Only those three pillars, in that order. "Engineer. Deploy. Orchestrate." is retired and must not appear.
- Sign-in surfaces: "Powered by CrowdSense · An Artefact Group company". Footers and emails: "Powered by Artefact Group".

## Colour

Colour depends on the surface. Pick one palette per surface and do not mix them.

The three blues each have a job: `#0000EE` is site UI (buttons, headings accents), `#1070FF` is the logo and links, `#58A6FF` is dark consoles.

### Logo colours

| Token | Hex | Use |
|---|---|---|
| CrowdSense Blue | `#1070FF` | Outer bars, `mask-icon`. |
| CrowdSense Orange | `#FFA266` | Middle bar. |
| Tile ground | `#0D1117` | App-icon tile and opaque icon ground. |

### Third-party forks

The web flasher and client web forks use Pulse Blue `#58A6FF` as the dark-mode accent on `#0D1117`. On light backgrounds use `#0969DA` for text.

## Type

| Role | Family | Source |
|---|---|---|
| Headings (site, Core, Responder, Unit) | Bricolage Grotesque, 600 to 700, tight negative tracking at display sizes | |
| Body | Karla (Responder and Unit also allow Inter) | |
| Numerals and mono on the site kit | IBM Plex Mono | |
| Mono in the apps | Space Mono. JetBrains Mono only where Grafana needs it | |

- Fluid display scale on the site: hero up to 80px (700, -0.022em), display up to 64px, heading up to 52px (600), title up to 34px (600).
- Self-host fonts. Do not call an external font CDN.
- Bracketed mono tokens use Space Mono, uppercase.
- Each surface keeps its own set as listed above. There is no "Inter and JetBrains Mono for all web apps" rule.

## Never

- Never use the retired orange ripple tile, the "P3 heartbeat mark", or an invented "CS" favicon.
- Never put the tile in an in-page logo slot.
- Never recolour or redraw the three bars.
- Never put the gradient on text glyphs.
- Never convey status by colour alone.
- Never mix the live-ops palette and the Artefact palette on one surface.
- Never restore the upstream company name or location on login, register, onboarding or the footer. Keep the licence file. Credit upstream authors in NOTICE only.
- Never use "Engineer. Deploy. Orchestrate." or any other three-word line as the tagline.
