# RPlayz v47 — 5 Standalone 3D Browser Games

A dark cyberpunk game hub containing five playable 3D browser games. Every game page has **Three.js r128 inlined directly into the HTML**, so each `games/*.html` file is self-contained and can be opened from `file://`, copied to a phone, or hosted on any static web server without a CDN request.

## What changed in v47

### Shared across every game

- **Unified pause menu** with Resume, Restart, Level Select (where applicable), Main Menu, plus **Settings**: Graphics (Auto/Low/Med/High), Sound, Music and Vibration.
- **Automatic quality tiers with recovery**: a shared FPS watchdog steps quality down under sustained load and back up when the device recovers; pixel ratio is capped (1.75× mobile / 2× desktop) on top of each game's own caps.
- **Auto-pause when the tab is hidden**, plus input release so boost/fire/stick state never gets stuck.
- **Gamepad support** through the standard mapping (sticks/D-pad = movement/steering, A/RT = primary, X = reload/action, Y/X = rolls, Start = pause), alongside touch, keyboard and mouse.
- **Synthesized music engine** (per-game mood: synthwave, arcade, meadow, puzzle, flight) plus shared UI SFX; the games' existing procedural SFX are preserved.
- **Haptics** gated by the Vibration setting.
- **Real progress storage** in a new `rplayz_progress_v47` key (level unlocks, 1–3 stars, best runs). All previous save keys (`neon_racer_best`, `bloom_best`, `tile3d_best`, `rplayz_station_bots_best_v1`, `aero_flight_3d_save_v1`, and each game's graphics key) are untouched.
- The service worker cache is now **`rplayz-v47`** and old caches are removed on activation.

### Neon Racer 3D

- **10 hand-tuned sectors** with distinct weather (dawn, rain, clear night, sunset, storm, snow, fog, blizzard, heat flare, ultimate storm), traffic density and goals (distance / coins / score / nitro time), plus an **Endless Run** mode.
- Level-select screen with unlocks and 1–3 stars; weather drives fog, lighting, rain/snow particle pools and lightning flashes.
- Goal HUD pill, level-complete/fail flow, and run recording.

### Shoot the Botz 3D

- Expanded from 5 waves to **10 operations** with rising difficulty and a level-select map.
- **New bot classes**: fast Stingers, armored Juggernauts, plus **two bosses** — The Colossus (op 5) and Omega Overlord (op 10) — with boss health bars, spread projectile attacks and minion summons.
- **4 weapons** (Pulse Rifle, Viper SMG, Breacher shotgun, Rail Cannon) with distinct mags, fire rate, damage, spread and projectiles; weapon strip + number keys / D-pad switching.
- Endless Siege mode with escalating waves and periodic bosses.

### Bloom Defender 3D

- **8 garden levels** with wave-count goals, rising enemy mixes and a level-select map.
- **New foe types**: fast Ember Imps and armored Cinder Brutes, plus **two bosses** — the Magma Titan (level 4) and Ember Sovereign (level 8) — with boss bars and minion summons.
- Star ratings based on remaining Bloom health; Endless Garden mode.

### Tile Merge 3D

- **10 puzzle goals** with move limits and **immovable crystal obstacles** that split the board into slide segments, plus the original **Classic 2048** mode.
- Obstacle-aware merge engine (segments slide independently around rocks), goal/moves HUD, star ratings from move efficiency, and a level-select map.

### Aero Flight 3D

- Keeps its exact look, its **4 courses** and all existing systems.
- Adds the shared settings panel inside its native pause menu (graphics mapping to the 1–6 bar scaler, Sound/Music/Vibration), gamepad mapping, haptics, synth music, and real run/progress sync to the hub.

### Hub

- The fake pilot leaderboard is replaced by the player's **real top runs** aggregated from `rplayz_progress_v47` and the legacy best-score keys.
- Every game card now shows **level/course progress, star totals, completion % and unlock count**; the score cards show the same summary.

---

## What changed in v46

## Games

| Game | File | Recommended orientation | Controls |
|---|---|---:|---|
| **Aero Flight 3D** | `games/aero-flight.html` | Landscape | `A/D` or `←/→` turn, `W/S` or `↑/↓` pitch, `Shift`/`Space` boost, `Q/E` roll, mouse steering optional, touch pad + BOOST on mobile, `Esc` pause. |
| **Bloom Defender 3D** | `games/bloom-defender.html` | Landscape | `WASD`/arrows or the left touch stick move the Hydro-Bot; `Space`, the SPRAY button, or pointer/touch on the scene sprays water. |
| **Neon Racer 3D** | `games/neon-racer.html` | Portrait | `A/D` or `←/→` steer; hold `Space`, `↑`, or the NITRO button for boost; on-screen ◀ ▶ buttons are available on touch devices. |
| **Tile Merge 3D** | `games/tile-merge.html` | Portrait | Swipe in any direction, or use `WASD`/arrow keys. |
| **Shoot the Botz 3D** | `games/shoot-the-botz-3d.html` | Landscape | Drag the mouse or touch screen to aim; hold mouse/fire or tap FIRE to shoot; `A/D` or `←/→` strafe; `R` reloads; `Space` fires; `Esc` pauses. |

High scores and graphics preferences are stored in `localStorage` where supported.

## What changed in v46

### Standalone/offline conversion

- **All five games:** the exact Three.js r128 build from `js/three.min.js` is inlined into each game HTML.
- CDN `<script>` fallbacks and external Three.js script tags were removed.
- Each individual game HTML can now be copied alone and played offline; the `js/` folder is retained as the source copy and licence location.
- `sw.js` uses cache **`rplayz-v46`** and precaches the hub, manifest, icons, Three.js source/licence, and all five game pages.
- The service worker deletes older RPlayz caches during activation.

### Bloom Defender 3D

- Sculpted vertex-displaced meadow terrain with a sunken pond and animated fresnel water.
- Lily pads, flowers, instanced reeds and cattails, curved grass clumps, instanced wildflowers, ferns, jagged multi-tier pine boughs, noise-displaced mossy boulders, and spotted mushrooms.
- Expressive faces for the Giant Bloom and Hydro-Bot, including blink, smile, worry, and brow/mouth animation.
- Magma enemies rebuilt with arms, claws, crystal shards, angled brows, and fanged jaws.
- Pooled expanding splash and shock rings plus ambient pond ripples.
- Menu card and HUD restyle.
- **v46 review fix:** the reed/cattail instancing block now uses its own `_rd` `Object3D`, removing a temporal-dead-zone error caused by referencing the later curb/foliage `_d` declaration.

### Tile Merge 3D

- Portrait camera framing now projects the board corners and chooses a zoom that keeps the complete board visible instead of clipping the front corners.
- Gallery-style backdrop with panel wall, rotating halo/rings/ticks, neon fins, volumetric beams, and floor glow rings.
- Pooled merge shockwave rings and arrival flash pools.
- Sparks and shockwaves are triggered when merging tiles reach the collision point rather than when the move starts.
- Hint, game-over, and HUD polish; duplicate loop registration was removed.

### Shoot the Botz 3D

- The GPU-test button handler is assigned once during setup instead of being reassigned every frame.
- Event listeners and the animation loop are registered once; the per-frame listener/rAF duplication from the older file was removed.
- **v46 review fix:** the main `animate()` function again schedules its next frame with `requestAnimationFrame(animate)`. The initial tail call starts the loop; the in-loop call keeps it alive.
- Bots now play a death topple/flail/sink animation, hit scale-punch, death shockwave rings, extra debris/dust, and reset cleanup.

### Neon Racer 3D

- The v44 visual remaster is retained: rain-soaked cyber expressway, procedural supercar and traffic, layered megacity, wet-road reflections, neon signs, bloom, rain, tire mist, debris, and quality presets.
- v46 adds the standalone inlined Three.js build and cache/version update; no intended gameplay, scoring, save-key, or physics changes were made in the packaging pass.

### Aero Flight 3D

- The canyon flight game, terrain data, six-level graphics scaler, touch flight pad, boost control, mouse-steering option, and pause/restart flow are retained.
- v46 adds the standalone inlined Three.js build and verifies the single animation-loop/listener structure.

## Run locally

### Open a game directly

1. Unzip `rplayz-v46.zip`.
2. Open any file in `games/` with a modern WebGL-capable browser.
3. Because Three.js is inlined, the game does not need a local server or internet connection.

### Run the full hub with PWA/offline caching

The hub uses an iframe and relative links. It can be opened directly, but service-worker installation and PWA offline caching require an HTTP origin.

```bash
# Run this from the extracted directory that contains index.html
python3 -m http.server 8090
```

Then open <http://127.0.0.1:8090/>.

For GitHub Pages, upload the contents of this folder to the repository root and enable **Settings → Pages → Deploy from a branch (`main` / `root`)**.

## Offline and file:// notes

- **Direct game files (`games/*.html`):** fully self-contained after v46; no `js/three.min.js` request is made.
- **Full hub from `file://`:** the page and relative game iframes should work, but browsers do not allow service-worker registration on `file://`; the PWA install/offline cache therefore requires `http://localhost`, `http://127.0.0.1`, a LAN server, or HTTPS hosting.
- **PWA offline mode over HTTP(S):** after the hub and games have loaded once, `sw.js` precaches the complete shell and all five game pages.
- If a browser blocks local file features, use the small static server command above.

## File layout

The release archive preserves the original flat root layout:

```text
rplayz-v46.zip
├── index.html
├── manifest.json
├── sw.js
├── README.md
├── assets/
│   ├── icon-192.png
│   └── icon-512.png
├── games/
│   ├── aero-flight.html
│   ├── bloom-defender.html
│   ├── neon-racer.html
│   ├── shoot-the-botz-3d.html
│   └── tile-merge.html
└── js/
    ├── three.min.js
    └── THREE-LICENSE.txt
```

## Compatibility and testing notes

- Requires a modern browser with WebGL/WebGL2 support.
- Software-rendered headless/CI passes (SwiftShader or Mesa llvmpipe, depending on the host) are useful for console errors, layout/overflow, interaction smoke tests, screenshots, and animation-loop liveness. Their FPS numbers are **not** representative of real phone or GPU performance.
- Physical Android/iOS GPU performance, thermal throttling, touch ergonomics, and installed-PWA behavior still require testing on real devices.
- Audio starts only after a user gesture in browsers.

## Asset sources and licences

| Asset | Source | Licence |
|---|---|---|
| Three.js r128 (`js/three.min.js`, inlined in each game) | Three.js upstream release | MIT © 2010–2021 three.js authors; full text in `js/THREE-LICENSE.txt` |
| Game code, UI, and v46 procedural geometry/effects | RPlayz project files | Provided with this project; no additional third-party runtime code was added |
| Game textures, particles, and audio | Runtime `<canvas>`, geometry, and Web Audio synthesis in the HTML files | No external image/audio sample files are required |
| Hub icons (`assets/icon-192.png`, `assets/icon-512.png`) | Project-provided artwork | Included with the project |
| Fonts | System UI font stack | Operating-system/vendor fonts |
| External scripts, stylesheets, fonts, images, and audio samples | None referenced by the game pages | — |
