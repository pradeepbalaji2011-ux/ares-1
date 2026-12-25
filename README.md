# ARES-1 — 3D Mars Base Builder

A standalone, zero-build-step 3D Mars colony builder and survival simulation built with **Three.js (r164)**, procedural terrain/textures, and Web Audio API sound synthesis in a single self-contained `index.html`.

**Play Live:** https://pradeepbalaji2011-ux.github.io/ares-1/

---

## Features

- **360×300m Utopia Planitia Map (36 Sectors `A1–F6`)** — Unlock sectors via the interactive Satellite Radar minimap, with 15 subsurface ore veins (Water Ice, Iron Ore, CO₂), 4 concentric Martian basalt ring roads (`R=34m`, `64m`, `86m`, `118m`), instanced streetlights, and smooth terrain-flattened building pads.
- **40 Buildable Modules Across 6 Categories** — Habitats, Command Citadel, Solar Arrays, Nuclear & Deuterium Fusion Reactors, Wind & Geothermal Power, Greenhouses, Hydroponic Towers, Bio-Dome Arboretum, Water/Iron/CO₂ Drills, Plasma Furnace, Orbital Mass Driver, Atmospheric Processor, Drone Hangar, Maglev Freight Terminal, Planetary Defense Laser, and more.
- **Dual Connectivity Graphs** — Pressurized tunnel/airlock network for habitats & life support, plus electrical relay network via Power Pylons (32m) and Substations (40m).
- **Autonomous Colonists, Rovers & Drones** — Click any colonist, 6-wheel rover, or quad-rotor drone to inspect live telemetry, follow/close-up camera tracking, or trigger surface patrols, drone scans, Earth trades, and surface expeditions.
- **Tech Tree & Terraforming** — Generate Research Points (`RP`) to unlock 13 colony upgrades and push the Terraforming Index (`0–100%`) through atmospheric and biosphere milestones.
- **Dynamic Hazards & Defense** — Dust storms, solar radiation spikes, power surges, hull breaches, meteor showers intercepted mid-air by Planetary Defense Lasers, plus 3 difficulty modes (**Normal**, **Survival**, **Builder**), **15 Achievements**, **10 Mission Objectives**, **Photo Mode (`P`)**, and **First-Person Surface Walk (`F`)**.

## Controls

| Key / Action | Effect |
|---|---|
| `Left Drag` | Orbit camera |
| `Right Drag` | Pan across Utopia Planitia |
| `Scroll` | Zoom in / out |
| `1 – 7` | Camera presets (`1` Overview · `2` Crown · `3` Mining · `4` Power · `5` Blueprint · `6` Spaceport · `7` Frontier) |
| `R` | Rotate placement ghost 90° |
| `X` | Delete selected module (50% refund) |
| `F` | Toggle first-person Surface Walk (`WASD` + `Shift`) |
| `M` / `H` / `P` | Toggle Radar Minimap / Ore Heatmap / Photo Mode |
| `Space` | Pause / Resume |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |

## Running Locally

Open `index.html` over any local static HTTP server (required for ES module / importmap support):

```bash
npx serve .
# or
python -m http.server 8080
```
