# Recreation report — windscreenworks

Source: https://windscreenworks.com.au · Routes: /about-us, /classic-car-glass, /contact-us, /get-free-quote, /, /services

## Proof: original vs the site imported into WWS
The repo was imported into WWS (Import from GitHub, public repo, no token), the draft's saved pages were rendered with WWS's own exporter
(the same build Publish runs) and compared with the live original at 1440, 1280, 768, 390 px. Cells are the share of differing pixels
(and the full-page height difference). Side-by-side images (original | WWS | difference) are kept with the migration runner under
`runner/state/proof/`.

| Route | 1440px | 1280px | 768px | 390px |
|---|---|---|---|---|
| /about-us | 2.3% (h +0%) | 2.6% (h +0%) | 5.6% (h +0%) | 4.3% (h +0%) |
| /classic-car-glass | 2.7% (h +0%) | 3% (h +0%) | 3.1% (h +0%) | 4.2% (h +0%) |
| /contact-us | 12.1% (h +0.1%) | 13.6% (h +0.1%) | 4.4% (h +0%) | 6.8% (h +0%) |
| /get-free-quote | 1.8% (h +0.1%) | 2% (h +0.1%) | 2.4% (h +0%) | 2.8% (h +0%) |
| / | 5% (h +0%) | 5.6% (h +0%) | 10% (h +2.1%) | 13.1% (h +1.8%) |
| /services | 3.9% (h +0%) | 4.4% (h +0%) | 1.8% (h +0%) | 5.8% (h +0%) |

Largest height difference: 2.1%. Worst pixel difference: 13.6% (/contact-us at 1280px).

## Settings applied to the imported draft (not yet set by the importer)
- Page background: transparent (negative-z section backdrops need it).
- Desktop scale-up: 1.25 (the generator emits the 1440 design at 0.8x so WWS's 1024-px column scales back to the original size).
- Menu: hamburger set per breakpoint where the original shows one.

## Known differences (WWS limitations, not content problems)
- Buttons with a transparent background and a border (outline buttons) lose their border and take WWS's default fill.
- The hamburger icon renders smaller and grey in WWS than in the original.
- Between 1024 and 1199 px WWS shows the desktop design where the original has its own layout.
- Form submission is not wired (no endpoint).
