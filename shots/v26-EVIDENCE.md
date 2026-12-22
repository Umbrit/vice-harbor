# Update 24 (v3.3.0) - "Up close": evidence

Build: from v3.2.0 (Update 23), `APP_VERSION = '3.3.0'`. Ship file: `ViceHarbor-Windows-x64.zip`, **219,511,161 bytes** (209.3 MiB), SHA-256 `e54ca6197eb26849dc4de73a7af3cde51e509d3c25dfab8bb1d7d5a6bc94bb47`. Inside the zip: `resources/app/web/round23.js` and `round21.js` are byte-identical to `public/`; `game.js` imports `./round23.js` and carries `3.3.0`.

## 1. Eye-height material reality (pictures `shots/r23_evidence_close_a.png`, `shots/r23_evidence_close_b.png`)

What changed (`public/round23.js`, applied on first tick, +3 draw calls = relief, patches, gutter grit; `__game.r23.enable(false)` undoes all of it for same-camera before frames):
- **Walls:** 6 hotel stucco sets, 1024 x 1024 canvas, world-space tile 3.6 m: fine speckle, blotches, trowel arcs, cracks, rain streaks, paint wear and flakes (map + bump, bumpScale 0.038, own wear seed per hotel). The merged hotel trim (`r18-hotel-trim`, the eye-height ground-floor band, flat cream before) gets world-space stucco UVs (position / 3.6 m) plus the stucco map and bump.
- **Art-deco relief:** 860 boxes / 30,960 vertices on the hotel fronts: reeded pilasters at 0.15 m pitch (0.07 x 2.44 x 0.075 m), dentils and plinth cap, reusing the trim material (1 draw).
- **Pavements:** new paver atlas 1024 x 1024, tile 3.6 m (8 x 8 slabs of 0.45 m): grout lines with bump, cracks, chipped edges, gum, stains; on `r18-plaza`, `r18-walk-west`, `r18-walk-east`.
- **Kerb:** 1024 x 128 kerb map with chipped arris, gutter-side grime and dribbles, chips and green growth, plus bump; tile 4.175 m.
- **Road paint:** wear map 512 x 512, tile 3.2 m (UV x0.5): worn-through aggregate showing dark, scuffs, chipped stroke edges; bump; paint colour kept (yellow stays yellow).
- **Road patches and gutter grit:** 8 repair quads at z = 48, 59, 70, 81, 92, 103, 114, 125 with tar border, oil spots and stains (1 draw); alpha grit strips along both gutters (1 draw). Drain grates, grates and manholes were already there from Update 22.
- **Glass:** `r18-hotel-lobby` gets a painted lit lobby interior (reception desk, marble columns, palms, downlights, RECEP board, glossy floor) and a wavy refraction uv warp (amplitude 0.022, uniform `uR23K`) in both `map_fragment` and `emissivemap_fragment`; `r18-hotel-glass` (hotel windows, physical glass from Update 22) gets the same warp so curtains bend.

### Numbers (`build/research/r23_close.py`, 1280 x 720 frames, 1:1 crops, before = r23 off, after = r23 on)

| view (1:1 crop 680 x 480 / 440) | flatness std32 before | after | hf before | after | repeat peak (30..460 px autocorrelation) before -> after |
|---|---|---|---|---|---|
| wall 1 m (09:00) | 14.37 | **84.11** | 4.34 | 7.81 | none -> 116 px rho 0.75 (= 0.15 m fluting at 1 m) |
| wall 2 m (09:00) | 23.90 | **56.00** | 4.72 | 7.31 | none -> 52 px rho 0.91 (= 0.15 m fluting at 2 m) |
| wall 3 m (09:00) | 46.61 | **66.31** | 6.11 | 8.37 | none -> **none** |
| lobby glass 1.85 m (13:00) | 14.10 | **64.35** | 4.39 | 6.62 | none -> 46 px rho 0.53 (interior detail) |
| pavement (east walk, 13:00) | 79.83 | 84.25 | 8.26 | 9.10 | none -> none |
| kerb + gutter (east kerb) | (same frame as pavement) | | | | |
| road patch + worn paint | 90.83 | 95.75 | 12.90 | 12.35 | none -> none |

- Flatness = mean standard deviation of luma in 32 px blocks x1000 (0 = flat colour). Edge noise hf = mean |luma - 5-tap binomial blur| x1000.
- Tiling repeat: stucco tile 3.6 m, pavers 3.6 m (0.45 m slabs), kerb 4.175 m, paint 3.2 m - all over 3 m. On the 3 m wall view no local autocorrelation maximum exists in lags 30..460 px (about 0.24 to 3.4 m); the peaks on the 1 m and 2 m views are the 0.15 m geometric fluting, not a texture repeat.
- Before frames were flat: wall before std32 14 to 24 with no structure; lobby glass before 14.10 (dark flat glass).
- Gutter: the east-kerb view is partly blocked by a parked van; the gutter reads as the dark strip with grit behind the kerb stone. This is a weak view (see Not proven).

## 2. Signage and lettering (picture `shots/r23_evidence_signs.png`, 1:1 crops at 20 m)

- 13 textures re-rendered from the text at the true plane aspect (`drawSignTexture(text, w, h)`): glyphs drawn at glyph height = 0.40 x plane height, tracking 10 % of glyph height, fitted to the plane width, 2x resolution, max anisotropy, mip linear.
- Hotel boards 15.5 x 1.42 m: old 1024 x 200 texture stretched **2.13x** horizontally on the plane; new 4096 x 384, stretch **1.00**. BAYSHORE 8.16 x 1.42 m: 1.12 -> 1.00. Blade signs 1.05 x 4.6 m: 0.91 -> 1.00 (new 512 x 2243). Roof sign OCEAN VIEW 4096 x 512. OCEAN VIEW: glyph 437 px, tracking 43.7 px; DIXON: glyph 868 px, tracking 86.8 px.
- Reading-distance crops (fov 36, camera 18.5 m from the sign, 1280 x 720): OCEAN VIEW and DIXON are readable with clear letter spacing; before, letters were narrow and bunched to the left half of the board.

## 3. Motion AA (pictures `shots/r23_evidence_motion_pan.png`, `shots/r23_evidence_motion_walk.png`, table `shots/r23_evidence_motion_table.png`)

What changed (`public/round21.js`): `uMove` = clamp(max(posJump / 0.06 m, angJump / 0.03 rad), 0, 1) is 1 for a fast pan or a 2 m/s walk step at 30 fps. It blends TAA history alpha, variance-clip gamma/box and sharpen to their motion values. New motion defaults: `taaAlphaMove` **0.34**, `taaSharpMove` **0.05** (were 0.22, 0.18). Still behaviour is unchanged (still alpha 0.05, sharpen 0.18).

| motion | setting | raw diff | MC residual | edge noise | change vs TAA off |
|---|---|---|---|---|---|
| fast pan 2.4 deg/frame, rail (4 frames) | TAA off (FXAA only) | 164.7 | 165.8 | 38.35 | - |
| | TAA on, Update 23 defaults (0.22, 0.18) | 180.8 | 179.4 | 30.41 | MC +8.2 %, noise -20.7 % |
| | TAA on, Update 24 defaults (0.34, 0.05) | 181.0 | **177.7** | 30.82 | MC **+7.2 %**, noise **-19.6 %** |
| | alphaMove 0.90 / 1.00 | 181.7 / 181.3 | 179.2 / 179.8 | 32.14 / 32.53 | no better |
| forward 2 m/s, 0.067 m/frame | TAA off | 124.9 | 97.70 | 57.63 | - |
| | TAA on, Update 24 defaults | 124.7 | **96.24** | **36.63** | MC **-1.5 %**, noise **-36.4 %** |
| sideways 2 m/s, 0.067 m/frame | TAA off | 158.5 | 25.47 | 57.89 | - |
| | TAA on, Update 24 defaults | 173.9 | **16.74** | **36.63** | MC **-34.3 %**, noise **-36.7 %** |
| strafe 1 m/s, 0.033 m/frame | TAA off | 103.0 | 23.81 | 57.67 | - |
| | TAA on, Update 24 defaults | 98.7 | **20.43** | **35.81** | MC **-14.2 %**, noise **-37.9 %** |

- Walking is emulated: the camera steps a fixed distance per rendered frame (0.067 m = 2 m/s at 30 fps; 0.033 m = 1 m/s at 30 fps) in software GL. Camera faces the hotel across the street; metrics on the facade region (180, 30, 920 x 350): forward uses zoom-MC about the image centre (best zoom 0.0043..0.0051), sideways and strafe use bilinear shift-MC (3.25 px and 1.75 px).
- **Fast pan cannot win:** no tested setting beats TAA off on the temporal residual (best +7.2 %); the new defaults still improve on Update 23 defaults by 1.0 % (MC 179.4 -> 177.7) and cut edge noise 19.6 %.
- Raw column is the unmoved-pixel difference; on sideways it rises while the motion-compensated residual falls 34 %, because every edge moves in the frame.

## 4. Reference match, third try (tables `shots/r23_evidence_bands.png`, `shots/r23_evidence_mad.png`, picture `shots/r23_evidence_refs.png`)

Band check (game = v3.3.0 base vs reference; luma 0..1, sat = mean chroma, R/G, B/G):

| pair | band | game luma | ref luma | d luma | game sat | ref sat | d sat | game R/G | ref R/G | game B/G | ref B/G |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ref_a | sky | 0.381 | 0.564 | -0.183 | 0.398 | 0.367 | +0.031 | 0.96 | 0.73 | 1.19 | 1.10 |
| ref_a | far buildings | 0.350 | 0.655 | **-0.305** | 0.387 | 0.190 | +0.197 | 0.96 | 0.96 | 1.07 | 0.95 |
| ref_a | mid buildings | 0.415 | 0.399 | +0.016 | 0.406 | 0.279 | +0.127 | 1.03 | 1.13 | 0.95 | 1.00 |
| ref_a | street | 0.355 | 0.420 | -0.065 | 0.461 | 0.307 | +0.154 | 0.99 | 1.23 | 1.06 | 1.09 |
| ref_a | pavement | 0.143 | 0.395 | **-0.252** | 0.594 | 0.349 | +0.245 | 0.77 | 1.21 | 1.40 | 1.05 |
| ref_b | sky | 0.137 | 0.230 | -0.093 | 0.851 | 0.469 | **+0.382** | 1.00 | 1.86 | 2.11 | 1.16 |
| ref_b | far buildings | 0.257 | 0.311 | -0.054 | 0.731 | 0.493 | +0.238 | 1.03 | 1.67 | 1.54 | 1.33 |
| ref_b | mid buildings | 0.270 | 0.224 | +0.046 | 0.633 | 0.586 | +0.047 | 1.10 | 1.75 | 1.25 | 1.33 |
| ref_b | street | 0.156 | 0.153 | +0.003 | 0.678 | 0.604 | +0.074 | 1.23 | 1.76 | 1.16 | 0.99 |
| ref_b | pavement | 0.128 | 0.092 | +0.036 | 0.830 | 0.530 | +0.300 | 7.21 | 1.71 | 3.66 | 1.00 |

One change at a time (all on top of the R22 post chain), MAD 640 x 360:

| variant | change | ref_a | ref_b | decision |
|---|---|---|---|---|
| Update 23 | shipped defaults | 80.38 | 63.88 | baseline |
| Update 24 base | hazeK 1.0, sat 1.05, temp 0.00 | **83.93** | **64.24** | shipped |
| S1 | sat 0.88 (addresses: all bands too saturated) | 84.29 (+0.36) | 64.29 (+0.05) | worse: reverted |
| T1 | temp +0.05 (addresses: R/G too low in ref_b) | 84.39 (+0.46) | 64.28 (+0.04) | worse: reverted |
| H1 | hazeK 1.6 (addresses: ref_a sky/far too dark) | 83.73 (-0.20) | 64.28 (+0.04) | mixed, net zero: reverted |

- No change lowered both; all reverted, defaults stay at R22 values (hazeK 1.0, sat 1.05, temp 0.0).
- Update 24 base is +3.55 (ref_a) and +0.36 (ref_b) above Update 23: the new wall, paver and kerb detail changes pixels that MAD counts as difference. MAD is pixel-level and does not reward detail.
- The ref_b pavement band (R/G 7.21 vs 1.71, B/G 3.66 vs 1.00) and the ref_a far-building and pavement darkness are still wrong. Not fixed this round.

## 5. Budget (table `shots/r23_evidence_budget.png`, same probe as Update 23: `sc_r22_probe_d.cjs`, software GL)

| tier / quality | fps | draw calls | single-frame calls | budget | headroom | status | triangles |
|---|---|---|---|---|---|---|---|
| low | 1.25 | 507 | 322 | 514 | +7 | INSIDE | 849,427 |
| medium | 1.00 | 407 | 406 | 631 | +224 | INSIDE | 921,760 |
| high | 0.75 | 543 | 542 | 590 | +47 | INSIDE | 1,301,464 |
| ultra | 0.75 | 796 | 550 | 914 | +118 | INSIDE | 2,068,687 |
| high + Standard image quality (fresh run) | 0.75 | 583 | 349 | 590 | +7 | INSIDE | 1,258,237 |
| high + Clean image quality (fresh run) | 0.50 | 582 | 349 | 590 | +8 | INSIDE | 1,238,526 |

- The 3 new R23 draw calls (relief, patches, gutter grit) are in these numbers. Update 23 probe: 339 / 409 / 540 / 804 calls, fps 1.25 / 1.0 / 0.75 / 0.5, Clean at high 534 -> 536 calls, fps 0.75 -> 0.50. Tier readings vary with the traffic loaded at that moment (low 339 -> 507, high 540 -> 543).
- In the first probe, the readings right after the ultra tier are higher (Standard 767 calls at 0.75 fps, Clean 759 calls at 0.50 fps) because ultra traffic is still loaded; the fresh run (`sc_r23_iq.cjs`, Standard 583 / Clean 582 calls, fps 0.75 / 0.50) is the Standard vs Clean comparison.
- Low tier headroom is only +7 calls.

## Not proven
- Fast pan temporal residual is still worse than TAA off (+7.2 % MC; Update 23 was +2.6 % on its scene, +8.2 % on this scene). Edge noise is lower (-19.6 %) but that is not enough for a win on the temporal number.
- MAD did not improve: 80.38 -> 83.93 (ref_a), 63.88 -> 64.24 (ref_b). No band correction lowered both; all reverted.
- Band gaps left open: ref_a far buildings and pavement too dark (-0.305, -0.252 luma), ref_b sky too saturated and too blue (sat +0.382, B/G +0.95), ref_b pavement over-magenta (R/G 7.21 vs 1.71), all walls slightly too saturated in ref_a.
- Car-window glass was not separately shot; the refraction proof is the lobby window and hotel windows.
- The kerb/gutter view is partly blocked by a parked van; the gutter grit strip is seen only as a dark strip.
- Walking translation was emulated at fixed step per frame in software GL (no real 30 fps run). fps numbers are software GL only, relative.
- Tiling repeat: measured by autocorrelation on rendered frames, not a per-pixel material ID pass; the 3.6 m period itself is by construction (world / 3.6 m UVs) and is longer than the 3 m view width at 3 m, so the "no repeat peak" result is partly by construction.

## Windows steps for Amrit
1. Open https://vice-harbor-75dm0r.freebuff.site/download/ and click the green Download button (219,511,161 bytes; check the SHA-256 shown on the page matches `e54ca6197eb26849dc4de73a7af3cde51e509d3c25dfab8bb1d7d5a6bc94bb47`).
2. If Windows SmartScreen says "Windows protected your PC": More info -> Run anyway.
3. Unzip the whole `ViceHarbor-Windows-x64` folder, then double-click `ViceHarbor.exe` inside it.
4. Click **Click to play**, press F11 for fullscreen. Quality: Settings -> tier low / medium / high / ultra; Image quality Standard / Clean.
5. Stand at eye height on Ocean Drive (walk to a hotel wall at 1 to 3 m), look at the kerb, the pavement, a lobby window, and a hotel sign from 20 m.

# Update 23 (v3.2.0) - "A clean image and a full street on every tier": evidence

Build: from v3.1.0 (Update 22), `APP_VERSION = '3.2.0'`. Ship file: `ViceHarbor-Windows-x64.zip`, **219,498,277 bytes** (209.3 MiB), SHA-256 `9bfbbc31689772a92308e365096487a9b13fa696410f1d54ed8de44717ad1ec9` (built by `node tools/build-desktop.cjs`; HEAD length 219,498,277 and the SHA-256 of the downloaded live file match). Every picture comes from the Electron app on the software renderer (SwiftShader, no GPU) at 1280x720. Electron was driven by `tools/r3.cjs`.

## 1. Image quality: shakier edges killed

### What changed (`public/round21.js`, on by default)
- **TAA v2:** 24-sample Halton(2,3) sub-pixel jitter (+/-0.5 px). One 3x3 gather gives (a) a weighted prefilter (centre 4, cross 2, corner 1), (b) the min/max box and the mean/variance. Variance clip at mean +/- 2 sigma, intersected with the 3x3 box grown by 0.5.
- **History:** running average `1/(n+1)` up to 20 frames, then 0.05 (still) / 0.22 (moving) mixed by speed. Depth reprojection (motion vectors, speed below 64 px). Cut when the camera moves more than 2.5 m, the view direction dot drops below 0.992, or the scene changes.
- **Sharpen after resolve:** 0.18 with a soft limiter 0.22, in the copy quad; FXAA stays after it.

### Proof: 1:1 crops, same camera, same frozen frame (`shots/r22_evidence_aa.png`, table `r22_evidence_aa_table.png`)
Before = FXAA only (TAA off). After = Update 23 defaults. Edge noise = mean |luminance - 3x3 mean| on edge pixels (gradient above 0.06) x1000. Edge gradient = sharpness on the same pixels.

| crop (1:1, 480x270) | edge noise before | edge noise after | change | edge gradient before | edge gradient after | change |
|---|---|---|---|---|---|---|
| balcony railings and fire escape | 37.22 | **36.42** | -2.1 % | 158.5 | 154.0 | -2.8 % |
| palm head and wires | 38.55 | **25.97** | -32.6 % | 156.4 | 123.7 | -20.9 % |
| OCEAN VIEW neon tubes | 47.44 | **35.78** | -24.6 % | 194.6 | 172.9 | -11.1 % |
| hotel roofline and cornice | 39.61 | **29.15** | -26.4 % | 162.6 | 143.6 | -11.7 % |

All four crops are DOWN (Update 22: railings +15.1 %, neon +4.9 %). Costs: all four crops are softer (gradient -2.8 to -20.9 %); the railings margin is small (-2.1 %). Strong diagonals (palm fronds, railing bars, neon tube edges, roof cornice) are in these crops. Neon crop = camera (200.9, 1.9, 68.6) to (196.1, 4.1, 61.2), fov 30, 21.4 h (the Update 22 camera sat inside the double-parked van after the queue change).

### Proof: pan, whole frame, 4 frames (`shots/r22_evidence_pan.png`, rail camera, crop region 150,110,860,480 in the full frame)
| pan | dx per frame | raw edge flicker before | after | motion-compensated before | after |
|---|---|---|---|---|---|
| slow, 0.45 deg/frame | 10.1 px | 110.35 | **108.08** (-2.1 %) | 138.77 | **138.45** (-0.2 %) |
| fast, 2.4 deg/frame | 53.8 px | 158.04 | 162.52 (+2.8 %) | 169.18 | 173.62 (+2.6 %) |

Slow pan: small gain. Fast pan: slightly worse (+2.8 %). Raw = edge pixels of frame 0 against frame 1 (no compensation). Motion-compensated = the same edge pixels compared after shifting by the measured pan offset, so static noise is not counted as shimmer. Walking-speed translation was not measured (no translation rig this round): the slow pan (about 10 px per frame) is the nearest case.

### Graphics setting, cost, and why not MSAA
- `public/ui.js`: Graphics menu row **Image quality: Standard / Clean (1.5x supersample)**, saved with the other settings (`imageQuality`). `public/game.js`: Clean multiplies the render scale by 1.5 (2.25x pixels).
- Measured on high tier, same view, back to back (`r22_probe_d.out`): Standard 534 draw calls, 1,418,953 triangles, 0.75 fps; Clean 536 draw calls, 1,418,961 triangles, 0.50 fps (software GL). Same draw calls, 2.25x pixels.
- MSAA was not shipped: in this chain (jittered TAA history, HDR target, bloom, post) a 4x MSAA colour+depth target costs 4x the memory of the colour and depth buffers and a resolve per draw; it also does nothing for shading and specular aliasing. Clean supersamples everything at the same draw-call count. Not measured on a GPU.

## 2. Crowd and queued traffic on every tier (`public/round21crowd.js`, `round18.js`, `game.js`)

Same kinds, lower counts. Every new actor has a tier (0 low, 1 medium, 2 high/ultra); queued cars have a tier too (low 3 cars, medium 5, high/ultra 7). Counts below = actors and cars inside the camera frustum of the Ocean Drive street camera (209.4, 1.75, 38) to (202.5, 1.5, 78), fov 58. Day 13.0, sunset 17.55 and night 21.6 give the same counts (verified for low, medium, high, and ultra night).

| tier | actors in frustum | strip + new | moving / posed | kinds | cars | queued | parked + moving strip |
|---|---|---|---|---|---|---|---|
| low | 21 | 9 + 12 | 5 / 7 | 8 | 15 | 2 | 5 + 6 |
| medium | 51 | 26 + 25 | 10 / 15 | 11 | 25 | 3 | 12 + 6 |
| high | 64 | 28 + 36 | 16 / 20 | 11 (2 kids) | 26 | 4 | 12 + 6 |
| ultra | 64 | 28 + 36 | 16 / 20 | 11 (2 kids) | 28 | 4 | 14 + 6 |

Table: `shots/r22_evidence_tiers.png`; street pictures: `shots/r22_evidence_crowd.png`; log `r22_tiers.out` + ultra night from `r22_probe_c.out`. In world: 84 actors total (Update 22: 36 strip + 48 new).
Not exact: low shows 12 of the 17 new people and 2 of the 7 queued cars; medium 25 of 35 (the rest are outside the frustum or in other kinds).

## 3. Pose contact (`round21crowd.js`)

- Seat heights: promenade bench 0.6725 m, cafe chair 0.635 m, bus shelter bench 0.645 m. Sitters get the hips at the seat: measured hip height above the seat for 15 sitters: 0.080 to 0.092 m (log `r22_contact.out`, `__game.r21.contacts()`).
- New sea-wall railing prop `r21-seawall-rail` (x = 213.45, z 30 to 94, top rail top at 1.2325 m, posts every 2.56 m, balusters every 0.32 m; props 7 to 8). Leaners moved to x 212.82, spine 0.38, chest 0.18, arms UpperArm -0.95 / LowerArm -0.30 so the forearms rest on the top rail. Photographers x 213.12, bench sitters x 212.90, bus sitter x 195.25.
- 1:1 zoom crops (sitter, leaner, bus-stop sitter): `shots/r22_evidence_contact.png`.
- Not done: no IK, no cloth; contact is a static pose set to measured heights.

## 4. Queued cars: creep, engine off, restart (`round21crowd.js`)

- 3 groups (7 cars): grp0 sedan 89.9 + sports 95.6 + van 101.8 (x 205.05, heading -z); grp1 taxi 20.6 + sports 14.9 (x 200.35, +z); grp2 sedan 27.6 (x 205.05, -z). Period 16 s, hold 5.5 s, start offset 2.0 s per group.
- Follower model: front car 5.4 m/s; follower 4.2 m/s if gap > 2.35 m, stops if gap < 2.05 m (hard gap 1.95 m). Front car respawns at the tail (u = tail - 2.2) when u > 15 m. Stopped car: engine off after 3.0 s (`engT`), brake lamps dark; crank 0.65 s when the group goes, engine on, brake lamps dim rolling / bright stopped.
- Printout (`r22_queue.out`, `__game.r21.queueState()`): t=0.4 s all engines on (u=0); t=4.3 s grp0 engines off (all 3); t=9.7 s still off; t=11.0 s engine on, sedan z 88.64 (u 1.27, v 2.2); t=12.9 s sedan z 80.85 (u 9.05, v 5.4), sports u 3.83 v 4.2, van u -0.57 v 3.6.
- Strip: `shots/r22_evidence_queue.png` (rows t=0.4 hold on, t=4.3 engines off, t=11.0 restart + creep 1.27 m, t=12.9 front car 9.05 m and cars 2/3 rolling). Frame `r22_q_2_crank` was caught just before crank and is not used.
- Not done: no per-car engine audio; the sim runs in the fixed-actor layer and pauses with `queuePause`.

## 5. Reference match: MAD scan and piece-by-piece

| variant | ref_a | ref_b | d ref_a | d ref_b | decision |
|---|---|---|---|---|---|
| v3.1.0 (shipped Update 22) | 80.38 | 63.53 | | | baseline |
| v3.2.0 base (TAA v2 + sharpen, Update 22 post) | 80.37 | 63.88 | -0.01 | +0.35 | shipped |
| A: finish soft (toe 0, vig 0.16, shoulder 0.95, contrast 0.12) | 80.70 | 63.93 | +0.32 | +0.40 | worse: reverted |
| B: finish neutral | 80.76 | 63.94 | +0.38 | +0.41 | worse: reverted |
| T1: saturation 0.92 | 80.39 | 63.88 | +0.01 | +0.35 | no gain: reverted |
| T2: saturation 0.92 + warm 0.05 | 80.69 | 63.95 | +0.31 | +0.42 | worse: reverted |
| T4: shoulder 0.68 | 80.37 | 63.91 | -0.01 | +0.38 | no gain: reverted |
| T5: saturation 0.92 + warm 0.06 + shoulder 0.70 | 80.69 | 63.96 | +0.31 | +0.43 | worse: reverted |
| T6: TAA off (Update 22 post kept) | 80.53 | 63.29 | +0.15 | -0.24 | ref_b better, ref_a worse: not shipped |

Final refs saved with the shipped defaults: `shots/r22_ref_a.png`, `shots/r22_ref_b.png`; MAD recomputed: ref_a **80.38** (v3.1.0 80.38), ref_b **63.88** (v3.1.0 63.53, +0.35). Table: `shots/r22_evidence_mad.png`; pictures: `shots/r22_evidence_refs.png`.
- Piece check (v3.1.0 vs reference, regions): ref_a ours median luma 0.247 vs reference 0.491 (mids too dark), mean 0.344 vs 0.487, p95 0.848 vs 0.862, saturation 0.443 vs 0.298, sky [0.386, 0.387, 0.472] vs [0.432, 0.594, 0.655] (ours darker, less cyan). ref_b ours mean 0.198 vs 0.202 (equal), median 0.111 vs 0.150, p95 0.784 vs 0.568 (highlights hotter), p5 0.005 vs 0.028 (blacks crushed), saturation 0.747 vs 0.536, sky [0.150, 0.111, 0.277] vs [0.357, 0.192, 0.222].
- What was changed: nothing. Every post change aimed at those pieces (A, B, T1, T2, T4, T5) was equal or worse and is reverted. T6 shows the +0.35 on ref_b comes from TAA v2 + sharpen (+0.59 with TAA on vs off; ref_a benefits 0.15 from TAA). The Update 22 post stays; `state.temp` (white balance) exists in the finish pass but stays 0.

## 6. Draw-call budget, same probe as Updates 21 and 22 (`r22_probe_d.out`)

Start view after the three ref shots, 4 s rAF, `__game.renderInfo()`; single-frame check = `__game.r21.frameInfo()`.

| tier | budget | probe draw calls | inside | probe triangles | single-frame calls / triangles | fps (software) |
|---|---|---|---|---|---|---|
| low | 514 | **339** | yes | 542,518 | 339 / 542,518 | 1.25 |
| medium | 631 | **409** | yes | 1,045,110 | 407 / 1,000,868 | 1.0 |
| high | 590 | **540** | yes | 1,407,554 | 538 / 1,363,312 | 0.75 |
| ultra | 914 | **804** | yes | 2,505,086 | 535 / 1,338,476 | 0.5 |

v3.1.0 on the same probe: 327 / 400 / 535 / 545 calls. The budget holds at all four tiers (high 50 under, ultra 110 under). Note: ultra probe calls vary with live traffic at probe time (an earlier v3.2 run read 606, single-frame 535); the single-frame check is the stable number. Table: `shots/r22_evidence_budget.png`.

## 7. Not proven
- Railings still-noise gain is small (-2.1 %); all four crops are 3 to 21 % softer.
- Fast pan is slightly worse (+2.8 %); walking-speed translation was not measured.
- The new crowd is complete on high and ultra only; low 12 of 17 new people, medium 25 of 35.
- Engine stop/restart is state, brake lamps and motion only (no engine sound per car).
- Pose contact is kinematic (hips set to seat heights; lean arms posed to rail height); no IK, no cloth.
- MAD did not improve (ref_b +0.35, ref_a 0.00).
- Windows GPU frame rate and Windows behaviour were not tested here (software GL only).
- Logs: `r22_final_a.out`, `r22_final_b3.out`, `r22_final_c.out`, `r22_final_d.out` (AA), `r22_pan_rail.out`, `r22_pan_fast.out`, `r22_tiers.out`, `r22_contact.out`, `r22_queue.out`, `r22_refsave.out`, `r22_probe_d.out`, `r22_probe_c.out` (ultra night), `r22_mad*.out`; builder `build/research/mk_r22_evidence.py`.
