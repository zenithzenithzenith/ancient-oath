# OBOL — the coin that came back

**Live demo:** https://zenithzenithzenith.github.io/ancient-oath/

A scroll-driven editorial piece: 120 still frames are streamed into the page and
scrubbed against scroll position on a canvas, so the hero moves like film rather
than like a video. Type splits into words and characters as each section enters,
arch-shaped layer stacks wipe past each other, and a closing "homage" section
replays panels as letterform plates.

One HTML file, no bundler, no network requests at runtime — only local fonts,
local frames and local scripts.

## Run

Double-click `index.html`, or serve the folder with any static server
(`python -m http.server`, `npx serve`, or anything else).

## Structure

| Path | Contents |
| --- | --- |
| `index.html` | markup, CSS and all animation logic |
| `obol-assets/js/` | GSAP, ScrollTrigger, SplitText, Locomotive Scroll |
| `obol-assets/frames/` | the 120 hero frames (`000.webp` … `119.webp`) |
| `obol-assets/img/` | arch layers, chapter layers, wordmark (all generated for this repo) |
| `obol-assets/fonts/` | Inter Tight, Newsreader, Pinyon Script + OFL texts |

## How the scroll works

A spring-lerped scroll value drives the frame index, so the sequence keeps
momentum instead of snapping to scroll ticks. `ScrollTrigger` handles section
boundaries, `SplitText` masks lines and characters for the reveals, and
Locomotive Scroll provides the smoothed container. The 120 frames load eight
requests at a time, frame `000` first and at high priority, with a
"n / 120" counter on screen until the pass completes.

## Fonts

Three Google Fonts families, all SIL OFL 1.1 — Newsreader for display, Inter
Tight for text, Pinyon Script for accents.

## Artwork

Every painting in `obol-assets/img/` — the two arch scenes, the figures cut out of
them, the hero and homage layers, and the lion emblem — was generated for this
repository with an AI image model, on a shared prompt describing one palette
(19th-century symbolist oil, ochre and slate) so the layers sit together. The
figures are composited onto transparent canvases at the same measured
bounding-boxes as the original layers, so the existing `--l/--t/--w` offsets in
the markup place them where the design expects. No third-party painting is
bundled.

The 120 frames in `obol-assets/frames/` are generated the same way: one coin-face
image from the same palette, spun in 120 steps so the scrub reads as a turning
coin. Nothing in this repository is somebody else's painting.

## License

Code is MIT — see [LICENSE](LICENSE).

GSAP and its plugins are under the GSAP Standard License, not MIT. Everything else
bundled here — fonts, footage frames, image layers — is either OFL or covered by
the MIT license above; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
