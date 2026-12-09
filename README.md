# Relics of Mossgrove Isle 🏝️✦

A complete, self-contained **low-poly first-person treasure hunt** built with Three.js — one `index.html`, zero external assets (all geometry, audio & textures are procedural).

## 🎮 Play

**Live:** deploys instantly on Vercel (see below) — or just open `index.html` through any static server:

```bash
npx serve .          # or: python3 -m http.server 8731
```

> Note: opening the file via `file://` works in most browsers, but a local server is recommended because Three.js is loaded as an ES module from CDN.

### Controls

| Key | Action |
|---|---|
| Mouse | Look |
| WASD / Arrows | Move |
| Shift | Sprint |
| Space | Jump |
| Esc | Pause |

### Goal

Collect all **9 glowing relics** scattered across the island before the 60-second timer runs out. Each relic caught adds **+4s** to the clock. Follow the golden light beams or watch the minimap (bottom-right).

## 🚀 Deploy to Vercel

**Option A — one click:** [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Ferlinumardani%2Frelics_omi)

**Option B — CLI:**

```bash
npm i -g vercel
vercel            # preview deploy
vercel --prod     # production deploy
```

**Option C — GitHub integration:** import [erlinumardani/relics_omi](https://github.com/erlinumardani/relics_omi) at [vercel.com/new](https://vercel.com/new). No build command, no output directory — Vercel serves the static `index.html` automatically.

## 🛠 Tech

- **Three.js r160** via ES module CDN (jsDelivr) — the only network dependency
- Flat-shaded low-poly world: procedural terrain, layered pine/broadleaf trees, instanced grass & flowers, ruins landmark, animated fire & flicker lights
- Pointer Lock FPS controls with terrain-following collision, sprint FOV kick, head bob & viewmodel lantern
- Synthesized Web Audio SFX (pickup chime, jump, footsteps, timer warnings, win/lose) — no audio files
- Live HUD: score, countdown timer, crosshair, **+4s popups**, circular minimap radar