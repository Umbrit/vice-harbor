# Round 72 (Update 72) — v3.51.0 evidence: the real play view fixed

Base: v3.50.0 (Update 71, R70). Date: 2026-12-26. Top priority this round was Amrit's real gameplay view at Vice Beach 13:00 (two screenshots from the Windows build), not ref_b. Every change is at source in the scene / materials / light rig. Nothing was hidden, no camera gate, no 2D card, no pixel scaling. No file inside the ref_b camera layers (round18, round24, round31–round35, round39) was edited. The ref_b det harness was not rerun this round; `dayExp` is gated to full day (`(day − dusk − 0.3)/0.5 × (1 − night)`), so it is 1.0 at ref_b's 21.4 h night frame.

## What was wrong (found by raycast, scene dump and the R21 breakdown in the play camera)

| # | Reported | Cause found |
|---|---|---|
| 1 | White blocky avatar / vehicle | (a) the character GLBs carry flat colour-only materials (`Skin_3`, `Face_Casual_Man`, `Hair_Black`, `Denim`, `Tee_Navy` — no map), and the buy-clothes tint set `map = null`; (b) the procedural vans/buses (`round10.js` `customMesh`, slot `r10-van`, 8 of them) were one flat paint colour = white boxes; (c) the daylight exposure at 13:00 blew the white coral sand + paint specular to near-white (sun 3.0 + hemi + bloom) — 28 GLB car bodies confirmed GLB + 18 mapped materials each, so the "white car" was exposure, not a missing GLB. |
| 2 | Flat blue plane with straight edges, dark-green slab, green patches | water was a `PlaneGeometry(1400, 1700)` at x 240..1640: its own straight west edge sat 1.5 m from the sand end (x 241.5); the grass sheet ran to x 510 at y 0 under the sea, so every wave trough (water y 0.05 ± 0.04) lifted a 300 m green slab out of the water; the seabed was a flat −0.55 plane from x 241. |
| 3 | Flat painted hotels, flat palms, plain sky | the hotel row / relief / palms / sky are the R18/R23/R24–R35 layers and are already 3D (DIXON brick windows, Ocean View roof sign, Coral Sands awnings, palm trunks + fronds, lifeguard hut). They read flat because the noon frame was washed out (hotel patch luma 0.44, saturation 0.346). |
| 4 | Lag | measured cost structure below (cars 39 % of play-view triangles at the beach, crowd actors 31 % on Ocean Drive, GTAO normal pass 18 %). |

## The edits (4 source files + version)

1. `public/realism.js` — `createWater`: plane 1600 × 1700, 136 × 140 segs, centre (900, 0.05, −135) → x 100..1700; `transparent: true, depthWrite: true`; new fragment logic `bedHeight(p)`: beach shelf `0.02 − (x − x0) · 0.062` with `x0 = 241.5 + 1.1 sin(0.05 z + 0.7) + 0.45 sin(0.13 z + 2.1)` inside the beach (|z| < 236..246), land edge x 180 outside; `discard` when `vFlat.x < 179` or `depth = vWorld.y − bed < 0`; depth-colour ramp `depth / 2.0` (was `(x − 243.5 + 0.6) / 44`); pale sheet tint over the first 10 cm; swash foam `smoothstep(0.24, 0.015, depth)`; breaking bands keyed to `band = depth / 0.062`; alpha 0.30 → 1.0 over 0.015..0.40 m depth.
2. `public/realism.js` — `charMaps()` / `prepareCharacter` / `instantiateCharacter`: generated 128² detail maps (cloth knit, denim twill, hair strands, skin mottling), near-white so the GLB colour still tints them; `shirtColor` tint keeps `charMaps().cloth` instead of `map = null`. Applies to the player and every character GLB (peds, actors).
3. `public/game.js` — terrain: ground plane 590 × 810 at x −115 (x −410..180, was −410..510); `r7-sand` is now one BufferGeometry: 4 dry-sand columns (x 179.5..241.5, y 0.02) + 7 shelf columns to x 268 / y −1.612 (slope 0.062) with vertex colours (wet band 0.60–0.64 near the waterline → 0.84 dry-ish → 0.78 submerged), `sandMat.vertexColors = true`; seabed 314 × 810 at (425, −1.6, −135). `APP_VERSION = '3.51.0'`.
4. `public/round26.js` — `dayExp: 0.70` (was 1 = off): the existing daylight exposure lever, full-day-gated. `sandRoll` untouched (0).
5. `public/round10.js` — `vanLiveryTex()` in `customMesh`: 512 × 256 canvas map on the van/bus body (panel seams, sliding-door outline, belt-line crease, rivet rows, door handle, fuel flap, sill grime), colour still tints the paint.
6. `public/download/index.html` — Update 72 · v3.51.0 page (Update 71 kept as previous).

## Before / after from the same play cameras (1280 × 720, high tier, 13:00 clear, holdCam + teleport + setCam)

| View (camera) | Before file | After file |
|---|---|---|
| Beach on foot, looking west at Ocean Drive — `teleport(240.2, 42); setCam(1.30, 0.055)` | `before_beach_foot.png` | `after_beach_foot.png` |
| Water edge — `teleport(242.2, 44); setCam(0.10, 0.125)` | `before_shore_edge.png` | `after_shore_edge.png` |
| In a vehicle at the beach — `teleport(236.5, 62); bringCar('taxi', 0.4, -1.0, 1.45); toggleCar(); holdCam(false)` | `before_beach_incar.png` | `after_beach_incar.png` |
| Ocean View hotel wall — `teleport(196.5, 60); setCam(1.62, 0.20)` | `before_hotel_wall.png` | `after_hotel_wall.png` |
| Ocean Drive street — `teleport(202.0, 47); setCam(0.30, 0.04)` | `before_street.png` | `after_street.png` |
| Night, same street / beach (21.6 h, high) | — | `perf_street_night.png`, `perf_beach_night.png` |
| Low tier, same views (13:00, auto scale 0.62) | — | `low_beach.png`, `low_shore.png`, `low_street.png` |

Crops sheet: `r72_crops.png` (rows before/after; columns avatar, water edge, hotel row). Raw numbers: `stats.json`, `numbers.json`.

### Image numbers (sRGB 0..255, region means; `stats.json`)

| Region (box) | Before mean RGB · sat | After mean RGB · sat |
|---|---|---|
| Beach sand, beach-foot view (300,470,1000,700) | (213, 213, 209) · 0.034 | (212, 215, 197) · 0.091 |
| Hotel row, beach-foot view (0,140,960,340) | (114, 111, 123) · 0.346, luma 0.440 | (87, 89, 102) · 0.407, luma 0.351 |
| Sea, water-edge view (820,300,1270,560) | (177, 205, 187) · 0.206, luma 0.774 | (135, 178, 176) · 0.345, luma 0.662 |
| Whole-frame saturation (beach_foot / shore_edge / incar / street / hotel_wall) | 0.157 / 0.163 / 0.125 / 0.359 / 0.433 | 0.206 / 0.215 / 0.157 / 0.404 / 0.485 |
| Whole-frame luma (same five) | 0.659 / 0.713 / 0.721 / 0.412 / 0.365 | 0.627 / 0.679 / 0.713 / 0.375 / 0.309 |

### What the play view shows now (from the after files)

- **Water / shore:** white sand → wet darker sand band → pale translucent swash → turquoise shallows → teal → deep blue, with a white foam line that rides the swell run-up and two softer rolling foam bands; the waterline curves along the beach (no straight polygon edge, no green slab, no green trough patches). The yellow boat sits in a foam collar at the waterline. Night: dark blue sea with a pale foam line at the tideline.
- **Avatar / cars:** the player reads as a textured figure (blue knitted tee, brown coat, twill jeans, sneakers, skin/hair detail), the taxi in the vehicle view is saturated yellow with roof sign, glass, wheels and a cast shadow, the parked cars are textured GLBs, the vans now carry panel seams, a belt-line crease, sliding-door outline and sill grime instead of flat white.
- **Ocean Drive:** Ocean View roof sign tower, Coral Sands with brick texture, lit ground-floor windows, awnings and menu boards, Starllite, Dixon, blue glass tower, lifeguard hut, beach umbrellas, sitters, palm trunks + fronds, far skyline, and shadow-map cast shadows under people and cars.

## Step 4 — play-view cost and tier pick (high tier, 13:00)

Method: `__game.r21.breakdown()` at the play camera (each step = `renderer.info.reset()` + one `renderNow()`), plus the HUD `renderInfo()` full-frame count.

| View | Scene pass (all) | Biggest contributor | 2nd | GTAO normal pass | Full frame (HUD) |
|---|---|---|---|---|---|
| Beach foot | 878 calls / 1.94M tris | cars 102 calls / 752k tris (39 %) — 28 far-LOD car shells (`vh-body-full`) at ~20k tris each | parked R18 64 / 447k; city peds 45 / 73k; queue 11 / 101k | 73 calls / 163k tris | before 1092 / 3.50M → after 1092 / 3.53M |
| Ocean Drive street | 702 calls / 1.78M tris | crowd actors 227 calls / 558k tris (31 %): 46 R21 crowd (117 / 286k) + 41 R18 actors (110 / 273k) | cars 109 / 542k (30 %) | 146 calls / 315k tris (18 %) | — (HUD at same view 1012 / 3.53M in the earlier probe) |

Other tiers at the beach-foot view (HUD): low 501 calls / 0.94M tris (tier config: 0.62 render scale, no AO/bloom/FXAA, shadow 1024, carRange 26; `r21.breakdown()` all = 553 / 1.15M). Medium and ultra were not captured this round.

Tier the game picks by itself on a discrete GPU: `classifyGPU()` (`round15.js`, first launch, `GFX.tier = 'auto'`) → **High**, scale 1.0 for RTX 20/30/40/50, RX 6000+/7000/9000, Arc A5xx/A7xx, Apple M2+ Pro/Max/Ultra; Medium for other real GPUs; Low for weak integrated/legacy. The AUTO controller then holds 16.6 ms: over budget ~1 s → scale −0.15 steps then high → medium; under 82 % for 5 s → step up. In this VM (SwiftShader) it picks Low at 0.62 (banner `GRAPHICS: LOW — picked for SwiftShader`).

**Not cut, and why:** the biggest two consumers (vehicle LOD shells, crowd characters) and the GTAO pass are all inside the locked ref_b frame; changing their LOD/range/samples would change ref_b pixels, which this round was told not to break. Frame time was only measurable on SwiftShader (software GL, ~10–20 s a frame) and is not a GPU number. A real-GPU number needs the Windows build on Amrit's PC: the game already writes `Documents\ViceHarbor-autoprobe.json` (Autoprobe / benchmark) — that file plus his GPU name tells which tier and which pass is the cost on his hardware.

## Delivery

- Zip rebuilt at level 6 from the fresh web tree: **223,202,265 bytes (212.9 MiB, 223 MB)**, sha256 `a0442512e6fc27869d69e281eca7a313fa3e2bb3bec1a6e8ea267359f66d5f33` (`build/r72_zipinfo.json`).
- Served zip: downloaded https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip → 223,202,265 bytes, sha256 equal (`sha_match: true`, `build/r72/launch.json`); HEAD 200 content-length 223202265.
- Live download page https://vice-harbor-75dm0r.freebuff.site/download/ : `Update 72 · v3.51.0`, `223,202,265 bytes (212.9 MiB)`, `The zip file is 223 MB`, `<h3>Update 72 highlights</h3>`, `Update 71 highlights (previous)` (`build/r72/live_download.html`).
- Fresh unzip → `build/r72/fresh/ViceHarbor-Windows-x64`: `APP_VERSION '3.51.0'`, game.js/realism.js/round26.js/round10.js/index.html identical to `public/`. The Windows exe cannot run on this Linux VM; the fresh `resources/app` tree was copied 1:1 over the Electron 45.8.2 Linux harness and launched with the shipped `index.html` unlocked, tier `auto`: menu `hasLock: false`, `Click to play`, in game HUD `$500 Bank $0 · 10:00 DOWNTOWN`, pause menu `v3.51.0`, console: 72 warnings, **0 errors, 0 exceptions, 0 loading failures** (`build/logs/r72launch.out`, shots `launch_menu.png`, `launch_ingame.png`, `launch_pause.png`; ready 36.6 s on SwiftShader).
- GitHub release v3.51.0 created from the commit with these shots.

## Files

Source: `public/game.js`, `public/realism.js`, `public/round26.js`, `public/round10.js`, `public/download/index.html`.
Scenarios: `build/research/sc_r72_probe.cjs`, `sc_r72_cars.cjs`, `sc_r72_views.cjs`, `sc_r72_perf.cjs`, `sc_r72_tiers.cjs`, `sc_r72_launch.cjs`, `r72_stats_crops.py`, `r72_zip.sh`, `r72_update_dl.py`, `r72_launch_parse.py`.
Shots in this folder: `before_*.png` / `after_*.png` (5 pairs), `r72_crops.png`, `perf_beach_high.png`, `perf_street_night.png`, `perf_beach_night.png`, `low_beach.png`, `low_shore.png`, `low_street.png`, `launch_menu.png`, `launch_ingame.png`, `launch_pause.png`, `p0_spawn.png`, `p1_beach_foot.png`, `p2_beach_incar.png`, `t1_*.png`, `stats.json`, `numbers.json`.
