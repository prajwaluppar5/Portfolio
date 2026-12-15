# Portfolio — Prajwal Uppar

A one-page, scroll-driven 3D portfolio. It takes its style from award-winning sites such as
landonorris.com (OFF+BRAND: Webflow, Lenis smooth scroll, GSAP, Rive), but the design and code here are original.

## Live site

<https://prajwaluppar5.github.io/Portfolio/>, served by GitHub Pages from the `main` branch root.

## Run it locally

- **Windows:** double-click `open_local.bat`. It opens <http://localhost:5199/>.
- **macOS/Linux:** `./open_local.sh`
- Any static server works (`python -m http.server`). Opening `index.html` straight from disk won't work, because browsers block ES modules on `file://`.

No build step. All libraries and fonts are saved in `vendor/` and `fonts/`, so it also works offline.

## What's in it

| Section | Effect |
|---|---|
| Loader | Counts up "solver" steps with a stress-legend progress bar, then the curtain wipes up |
| Hero | Name on the left, a particle gyroid lattice sphere on the right that assembles from an explosion |
| Marquee | Infinite ticker that speeds up and reverses with scroll velocity |
| About | Words light up as you scroll; stats count up |
| Experience | Cards centred. One scroll-scrubbed system: the gyroid splits into **LCA Tejas** (left) + **AMCA** (right), these re-form into the **CFRP monocoque** + **KA-RaceIng FS car**, then the halves join into one **gear**, then the **thesis molar** (sampled from the real CT-derived FE mesh), and back to the gyroid at Contact |
| Projects | Pinned horizontal scroll; each card has a procedural FE contour plot that deforms on hover; the thesis card cycles through real thesis figures |
| Toolkit / Contact | Hover fills, magnetic buttons, Karlsruhe live clock, custom cursor with labels |

The particles are coloured like an FEA result plot (blue → red, low → high stress). Moving the cursor scatters nearby particles; they re-form when it stops.

## Where the "3D assets" come from

There are none to license. Every shape except the molar is generated in code in `js/shapes.js` (three.js primitives,
extrusions and vertex displacement), then sampled into particles in `js/scene.js`. The molar is
`assets/molar.bin`: 50 000 points sampled from the outer surface of my own thesis FE mesh (enamel, dentin, pulp).
Project thumbnails are drawn on a 2D canvas in `js/main.js`, except the thesis card, which shows my own
thesis figures and Ansys results from `assets/thesis/`.

## Files

```
index.html          markup + content
css/style.css       layout, type, responsive rules
js/main.js          Lenis + GSAP ScrollTrigger choreography, loader, cursor, cards
js/scene.js         three.js renderer, particle morph shader, bloom
js/shapes.js        procedural shapes + fake stress fields
vendor/             three r180 (+ addons), GSAP 3.13 (+ ScrollTrigger, SplitText), Lenis 1.3
fonts/              Big Shoulders Display, Inter Tight, JetBrains Mono (OFL, via Fontsource)
```

## Editing content

All text is in `index.html`. Facts come from the Master CV in the KrazeBase vault. Push to `main` and the live site updates within a minute or two. Phone number and date
of birth are deliberately left out because the site is public-facing. To add a 3D shape: write a builder in
`shapes.js`, add it to `shapeBuilders`, `loadPoints` and `densityTrim`, then extend `p0..p6`, `pick()`
and `pickS()` in the shader in `scene.js` (currently 7 shapes, indices 0–6). Which shapes appear where is the `KEYS` list in `js/main.js`
(one keyframe per section; bodies A and B each own half the particles, so the same shape at the same spot reads as one model).

## CV download and link previews

- **CV:** put the public CV at `cv/Prajwal_Uppar_CV.pdf`. The "Download CV" buttons (hero and Contact) stay hidden until that file exists. Use a version without phone number or date of birth.
- **Link previews:** `og.jpg` (1200×630) is the image LinkedIn, WhatsApp and others show. Regenerate it if the hero changes.

## Licences

three.js (MIT), Lenis (MIT), GSAP (free GreenSock standard licence), fonts (SIL OFL 1.1).
