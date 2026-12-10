# Third-party notices

The MIT license in `LICENSE` covers the source code written for this project
(`Ancient Oath.html`, layout, styling, animation wiring, and the build of the
scroll-driven sequences).

It does **not** cover the files listed below. Each keeps its own license, and
those licenses continue to apply when you copy, modify or redistribute them.

## Code

| File | Component | Version | License |
| --- | --- | --- | --- |
| `obol-assets/js/gsap.min.js` | GSAP | 3.13.0 | GSAP Standard License (https://gsap.com/standard-license) |
| `obol-assets/js/ScrollTrigger.min.js` | GSAP ScrollTrigger | 3.13.0 | GSAP Standard License |
| `obol-assets/js/SplitText.min.js` | GSAP SplitText | 3.13.0 | GSAP Standard License |
| `obol-assets/js/locomotive-scroll.min.js` | Locomotive Scroll | 4.x | MIT |

GSAP and its plugins are free to use, including commercially, but they are
**not** MIT-licensed. Copyright 2008-2025 GreenSock / Webflow. The license
headers inside the minified files must be kept intact, and the files may not be
relicensed under this project's MIT terms.

## Fonts

All bundled fonts are Google Fonts families under the SIL Open Font License 1.1.
The full license text is next to the font files.

| Font | Files | License |
| --- | --- | --- |
| Inter Tight | `obol-assets/fonts/inter-tight-*.woff2` | OFL 1.1, see `OFL-InterTight.txt` |
| Newsreader | `obol-assets/fonts/newsreader-*.woff2` | OFL 1.1, see `OFL-Newsreader.txt` |
| Pinyon Script | `obol-assets/fonts/pinyon-script-*.woff2` | OFL 1.1, see `OFL-PinyonScript.txt` |

The OFL permits bundling and redistribution of the font files, provided the
license text travels with them and the fonts are not sold on their own.

## Media

`obol-assets/img/**/*.webp` and `obol-assets/img/logo-lion.png` were generated
for this repository with an AI image model and are released under the same MIT
terms as the code, together with the prompt and layer-alignment work needed to
make them sit in the page. No third-party painting is bundled.

`obol-assets/frames/*.webp` (the 120 hero frames) were also generated for this
repository: one coin-face image made with an AI image model, then spun frame by
frame with a script (118px-thick slab, transparent background, 1024×1024, 120
steps per revolution) so the scrub sequence reads as a turning coin. Same MIT
terms as the code.
