# neon-city-racer

**English** | [한국어](README.ko.md)

**Blade Runner Style Neon City Racer** — *NEON CANAL: City Pop Night Flight*

A city-pop reimagining of a Blade Runner–style flooded canal city, built with three.js and custom GLSL shaders.
Fly a hover car through an endless neon metropolis at sunset while a procedurally synthesized city-pop loop plays.

![NEON CANAL](docs/screenshots/11_canal_shops_steam.jpg)

## Quick start

1. Download or clone this repository.
2. Open `index.html` in Chrome.
3. Press **▶ PLAY**.

No build step or local server is needed. The whole experience lives in a single `index.html`.
An internet connection is required, because three.js and the web fonts load from a CDN.

## Controls

| Key | Action |
|---|---|
| W / S | Thrust / brake & reverse |
| A / D | Turn left / right |
| Q / E | Climb / descend |
| SPACE | Booster |
| Right-click drag | Orbit camera (R to reset) |
| Mouse wheel | Zoom |
| C / Left-click | Switch view (CHASE · CINEMA · SKYLINE · COCKPIT) |
| P | Toggle autopilot |
| M / V / H | Music / VHS effect / HUD |

The car starts on autopilot. Press any flight key to take manual control.

## Screenshots

| | |
|---|---|
| ![Title](docs/screenshots/01_title.jpg)<br>**Title screen** — cassette-tape style intro | ![Gameplay](docs/screenshots/02_gameplay_hud.jpg)<br>**Gameplay** — speed, altitude and boost HUD with a cassette deck |
| ![Sunset canal](docs/screenshots/03_canal_sunset.jpg)<br>**Sunset canal** — flying toward the striped sun | ![Booster](docs/screenshots/13_boost.jpg)<br>**Booster** — radial motion blur and wider field of view |
| ![Skyline](docs/screenshots/04_skyline_high.jpg)<br>**230 m altitude** — a skyline that stretches to the horizon | ![Orbit camera](docs/screenshots/12_orbit_view.jpg)<br>**Orbit camera** — looking down at blocks and glass domes |
| ![Twisted towers](docs/screenshots/05_twisted_towers.jpg)<br>**Varied architecture** — twisted towers, obelisks, spires | ![Twin megatower](docs/screenshots/06_twin_megatower.jpg)<br>**Twin octagonal megatowers** — neon rings and sky bridges |
| ![Pyramid](docs/screenshots/07_pyramid_arcology.jpg)<br>**Pyramid arcology** — a ~400 m megastructure | ![LED screen](docs/screenshots/10_led_screen.jpg)<br>**LED screens** — marquee, synthwave and equalizer animations |
| ![Shopping street](docs/screenshots/08_shopping_street.jpg)<br>**Canal-side shops** — first-person cockpit view | ![Floating shop](docs/screenshots/09_floating_shop.jpg)<br>**Floating shops** — neon underglow and paper lanterns |

## Features

- **Endless grid city**: canals and city blocks tile seamlessly in every direction. It includes a ziggurat, a pyramid arcology, twin megatowers, twisted towers, octagonal towers, twin towers with sky bridges and glass domes. A distant skyline backdrop runs to the horizon.
- **Free flight**: acceleration, banking turns, climbing and diving, boost energy, building collisions and four camera views plus an orbit camera.
- **Shader effects**: water reflections with ripples and vertical neon streaks, procedural window lights, a striped sunset sky with clouds and stars, rain, lightning, and searchlights.
- **City details**: animated LED screens, neon signs and holograms, ground-floor shops, Kowloon-style wall annexes and AC units, palm and cherry trees, street lamps, vending machines, trash bins, bridges, floating shops, and smoke and steam particles.
- **Traffic**: about 110 hover cars on 8 altitude layers. They are instanced, so all traffic takes only a handful of draw calls.
- **Post-processing**: bloom, city-pop color grading, chromatic aberration, VHS scanlines and grain.
- **Procedural audio**: a city-pop loop synthesized in real time with the Web Audio API (FM electric piano, octave bass, drums, lead). The engine sound, booster whoosh, rain and thunder are synthesized the same way. No audio files are used.
- **Adaptive quality**: resolution drops automatically when the frame rate falls.

## Tech stack

- [three.js](https://threejs.org/) r170 (ES modules via importmap)
- Custom GLSL shaders (ShaderMaterial, `onBeforeCompile` vertex wrapping for instanced props)
- EffectComposer: UnrealBloomPass + custom grading/VHS pass
- Web Audio API
- Canvas 2D for sign, billboard and LED text textures

All brands, signs and slogans in the city are fictional originals.
