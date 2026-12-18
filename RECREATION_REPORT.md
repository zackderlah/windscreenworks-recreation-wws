# Recreation report — windscreenworks

Source: https://windscreenworks.com.au · Routes: /about-us, /classic-car-glass, /contact-us, /get-free-quote, /, /services

## Proof: original vs the site imported into WWS
The repo was imported into WWS (Import from GitHub, public repo, no token), the draft's saved pages were rendered with WWS's own exporter
(the same build Publish runs) and compared with the live original at 1440, 1280, 768, 390 px. Cells are the share of differing pixels
(and the full-page height difference). Side-by-side images (original | WWS | difference) are kept with the migration runner under
`runner/state/proof/`.

| Route | 1440px | 1280px | 768px | 390px |
|---|---|---|---|---|
| /about-us | 43.9% (h +225.9%) | 46.8% (h +225.9%) | 42.3% (h +85.9%) | 29.8% (h +22.4%) |
| /classic-car-glass | 40.2% (h +124.7%) | 42.9% (h +124.7%) | 27.2% (h +27.7%) | 27.2% (h +15.1%) |
| /contact-us | 27.3% (h +171.9%) | 28% (h +171.9%) | 13.9% (h +24.9%) | 11.9% (h +9.9%) |
| /get-free-quote | 41.7% (h +159.3%) | 42.7% (h +159.3%) | 31.2% (h +55.6%) | 26.1% (h +21.8%) |
| / | 56.7% (h +140.2%) | 58.3% (h +140.2%) | 63.7% (h +30.6%) | 54.9% (h +13.8%) |
| /services | 38.1% (h +153.6%) | 41.5% (h +153.6%) | 30.8% (h +8.1%) | 30% (h +5.3%) |

Largest height difference: 225.9%. Worst pixel difference: 63.7% (/ at 768px).

## Settings applied to the imported draft (not yet set by the importer)
- Page background: transparent (full-width backdrops sit at negative z and an opaque page background hides them). The editor shows its dark stage through a transparent page, so the generator also paints the page colour as the lowest backdrop object of every section.
- Desktop scale-up: 1.25 (the generator emits the 1440 design at 0.8x so WWS's 1024-px column scales back to the original size).
- Menu: hamburger set per breakpoint where the original shows one.

## Known differences (WWS limitations, not content problems)
- Buttons with a border are rebuilt as a bordered box with the label as linked text (WWS's Button has no border), so they are no longer WWS Button objects.
- The hamburger icon is WWS's own: set to a dark 3-bar icon at about the original size and position, but the bars are thinner.
- Between 1024 and 1199 px WWS shows the desktop design where the original has its own layout.
- Form submission is not wired (no endpoint).
