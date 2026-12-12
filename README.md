# Syfy UI

A science-fiction control room as a single HTML page, inspired by **Stargate Atlantis** and **Ready Player One (OASIS)**. No framework, no build step: HTML, CSS, SVG, a little JavaScript and a small three.js bundle for the 3D city.

This is the monitor page of [ArcadeOS](https://github.com/tbuuol/monOS). It reads the device state from `status.json`; the repo ships a demo snapshot, so the page runs on its own.

![Atlantis](screenshots/atlantis-1920x1080.png)
![OASIS](screenshots/oasis-1920x1080.png)

## Run

The page loads `status.json` and a JavaScript module, so it needs a web server (opening the file directly does not work):

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000/.

- Theme switch top right, or by URL: `?theme=atlantis` / `?theme=oasis`
- `prefers-reduced-motion` is respected (static, connected gate)
- Demo mode: a `status.json` with `"demo": true` is a fixed snapshot; the page keeps the clock, load and graphs moving by itself. Without that flag the page shows exactly what the device reports.

## Layout

- `html, body` are fixed at `100dvw × 100dvh` with `overflow: hidden`: the page never scrolls, only panels scroll inside.
- One control-room look at every size: interlocking frames with chamfered corners, where header, tabs and footer reach into the chamfers of the panels next to them. The frames are computed in JavaScript as polygons from the real panel positions, applied via `clip-path`, and drawn as one SVG overlay.
- One scale factor `k` (CSS variable `--k`) sizes fonts, frames, tiles and spacing: 1 from 1800 × 900 up, smaller below (not under 0.6). `?k=0.8` previews any scale.
- The smaller the screen, the more compact, without big gaps:

| Stage | Window | Layout |
|---|---|---|
| A | from 1800 × 900 | three columns, gate chamber with four corner tiles (reference, `k = 1`) |
| B | from 1280 wide, from 480 high | same as A, scaled by `k`; the gate chamber keeps the 1920 aspect ratio, extra width goes to the side columns; a side column that would scroll gets denser in two steps (two-column sensors, lower bars, one-line sub texts) |
| C | 701–1279 wide, landscape | gate on the left, one panel with tabs **System · Processes · Log** on the right |
| D | phones (up to 700 wide) and every portrait screen (width < height), at any resolution | one column with tabs **System · Mesh · Processes · Log**; the corner tiles become a 2 × 2 grid under the gate |

## Panels

- **Gate:** 39 glyphs, 9 chevrons. Every chevron that lights up is a live mesh link; the radar inside shows the links.
- **3D city (Processes):** an Atlantis-style city in three.js. Processes are dots that move between rooms: they ride the lifts slowly, stay in a room for a while, and some work in the gate room at the top of the central tower. It has a soft glow (bloom, 4× multisampling) and a faint metallic sheen.
- **Performance, Sensors, Services, Chains, Network traffic, Staking, Log**: live values from `status.json`.

## Performance

- The 3D city renders at most 30 frames per second. It pauses when the tab or panel is hidden.
- Without WebGL, or with `?x=no3d`, the city falls back to a 2D map.
- Everything else that moves runs as **CSS animation on its own layer**: the GPU turns it without repainting. JavaScript only updates what changed, when new data arrives.
- To isolate effects: `?x=noblur,noscan,noclip,nocss,no3d`.

## Screenshots

| | Atlantis | OASIS |
|---|---|---|
| B: 1366 × 768 | ![](screenshots/atlantis-1366x768.png) | ![](screenshots/oasis-1366x768.png) |
| C: 1024 × 768 | ![](screenshots/atlantis-1024x768.png) | ![](screenshots/oasis-1024x768.png) |
| D: phone | ![](screenshots/atlantis-mobile-450x844.png) | ![](screenshots/oasis-mobile-450x844.png) |
| D: portrait 1080 × 1920 | ![](screenshots/atlantis-portrait-1080x1920.png) | ![](screenshots/oasis-portrait-1080x1920.png) |

Nothing is loaded from outside: fonts and three.js ship with the page.

Fonts: Orbitron, Rajdhani, Share Tech Mono (latin subset), SIL Open Font License 1.1, in `fonts/` with their licence texts. three.js © three.js authors, MIT licence (`lib/three-LICENSE.txt`).
