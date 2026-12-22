# Update 25 (v3.4.0) - "Match the reference with the world, not the filter": evidence

Build: from v3.3.0 (Update 24), `APP_VERSION = '3.4.0'`. Ship file: `ViceHarbor-Windows-x64.zip`, **219,519,757 bytes** (209.3 MiB), SHA-256 `910edee77e324573f4995f8594f91705d909f6ec5d01f2a297251c2c931cd25a`. Inside the zip: `resources/app/web/round24.js` (new) and `round15.js`, `game.js` byte-identical to `public/`. Live check (same day): download page 200 (219,519,757 bytes, Update 25 · v3.4.0, SHA shown), HEAD content-length 219519757, downloaded zip SHA-256 = build SHA-256, `POST /__upload/init` 404.

## 1. One change at a time in the world, post untouched (MAD 640 x 360; tables `shots/r24_evidence_mad.png`, `shots/r24_evidence_bands.png`; JSON `build/logs/r24_mad.json`)

Post settings (grade levers) are not touched by any change below. New `public/round24.js` (levers, `__game.r24.set/reset`), `public/realism.js` (sky uniforms `uR24Sky/Zen/Mid/Hor/SkyGainD/G/N/StarK`, `state.r24.sunFlip`), `public/round18.js` (presets `ref_c`, `ref_d`), `public/round15.js` (speed test hook `window.__vh24Speed`). Shipped defaults = sky 1, sunFlip 1, road 1, neon 1, fogFollow 0, ambWarm 0, far 0, farK 1, lowTrim 1.

| change | ref_a MAD | ref_b MAD | decision |
|---|---|---|---|
| base (v3.3.0, no lever) | 83.93 | 64.24 | - |
| sky: gradient rebuilt, final targets | 83.29 | 54.98 | KEEP |
| sky v4 (other targets) | 83.47 | 55.32 | reverted |
| sun: afternoon sun east over the sea (`sunFlip`) | 81.85 | n/a (night, no effect) | KEEP |
| road: pale warm concrete pavers + warm grey asphalt | 76.60 | 64.88 | KEEP |
| neon: softer pink ground wash, lights x1.5 | 84.03 | 62.56 | KEEP (ref_b) |
| fog colour follows the sky horizon | 84.44 | 64.13 | REVERT (+0.51 / -0.11) |
| warm night ambient | 84.36 | 64.08 | REVERT (+0.43 / -0.16) |
| far: pale albedo clone + emissive aerial light (farK 1) | 84.72 | 63.99 | REVERT (+0.79 / -0.25) |
| comboC: darker road + sky v4 + farK 2.5 | 74.34 | 54.36 | REVERT (worse than comboA on both) |
| comboA = sky + sun + road + neon = SHIPPED | **73.46** | **54.04** | SHIPPED (-10.47 / -10.20) |

Band table (luma 0-1, base to shipped vs reference; lower |d| is closer):

| band | ref_a base | ref_a ship | ref_a ref | ref_b base | ref_b ship | ref_b ref |
|---|---|---|---|---|---|---|
| sky | 0.38 | 0.43 | 0.56 | 0.14 | 0.15 | 0.23 |
| far buildings | 0.35 | **0.45** | 0.66 | 0.26 | 0.22 | 0.31 |
| mid buildings | 0.42 | 0.53 | 0.40 | 0.27 | 0.20 | 0.22 |
| street | 0.35 | 0.51 | 0.42 | 0.15 | 0.17 | 0.15 |
| pavement | 0.14 | **0.45** | 0.40 | 0.13 | 0.18 | 0.09 |

Shipped colour numbers: ref_a pavement R/G 1.07 (ref 1.21), B/G 0.93 (1.05), sat 0.159 (0.349); ref_b sky sat 0.468 (0.469), R/G 1.19 (1.86), B/G 1.19 (1.16); ref_b pavement R/G 2.11 (1.71, base 7.21), sat 0.551 (0.530, base 0.830).

Item 5 - bands that cannot be fixed without breaking another (both numbers):
- **Coarse road brightness vs MAD.** The brighter road fixes ref_a pavement luma (0.14 to 0.45 vs ref 0.40) but overshoots street (+0.086) and ref_b pavement (+0.089). The darker road variant gave pavement luma 0.375 in ref_b but cost MAD: comboC 74.34 / 54.36 against 73.46 / 54.04. Kept the brighter road.
- **Far buildings.** ref_a far luma 0.350 was expected to need a far lever. The far lever (albedo + emissive) moved luma only +0.03 and raised MAD (+0.79); the sun over the sea (`sunFlip`) is what fixed it (0.350 to 0.446, MAD 83.29 to 81.85).
- **Fog follows horizon.** ref_a worse (+0.51), ref_b better (-0.11). Off.
- **ref_c dusk sky.** The sky targets tuned on ref_a (golden) and ref_b (night) are too saturated at dusk in ref_c: without them 70.44, with them 75.57. Kept for the ref_a / ref_b wins (-10.47 / -10.20).

## 2. Two new reference pairs (`shots/r24_evidence_refs2.png`; references `/tmp/gta6ref/ref_11.jpg` = ref_c, `ref_05.jpg` = ref_d; presets in `public/round18.js`)

- **ref_c** = dusk corner with a tower at 45 degrees (18.0 h, cloudy, camera 209.5, 2.0, 12.0 looking at 194, 16, -20, fov 58).
- **ref_d** = beach-view street with palms against the sky (12.5 h, cloudy, camera 225.5, 1.7, 50.0 looking at 213.5, 5.5, 26.0, fov 56).

| pair | variant | MAD | sky luma (ref) | sky sat (ref) | sky R/G (ref) | far luma (ref) | mid luma (ref) | street luma (ref) | pavement luma (ref) |
|---|---|---|---|---|---|---|---|---|---|
| ref_c | v3.3.0 base | 70.44 | 0.396 (0.496) | 0.551 (0.132) | 0.81 (1.10) | 0.505 (0.498) | 0.408 (0.359) | 0.480 (0.286) | 0.170 (0.171) |
| ref_c | v3.4.0 shipped | 75.57 | 0.462 (0.496) | 0.651 (0.132) | 0.55 (1.10) | 0.498 (0.498) | 0.392 (0.359) | 0.482 (0.286) | 0.184 (0.171) |
| ref_d | v3.3.0 base | 102.29 | 0.524 (0.719) | 0.452 (0.249) | 0.83 (0.93) | 0.511 (0.649) | 0.440 (0.494) | 0.360 (0.689) | 0.230 (0.794) |
| ref_d | v3.4.0 shipped | 101.26 | 0.592 (0.719) | 0.424 (0.249) | 0.75 (0.93) | 0.539 (0.649) | 0.463 (0.494) | 0.366 (0.689) | 0.219 (0.794) |

ref_c: worse by 5.13 (dusk sky over-saturated). ref_d: better by 1.03 (sky luma gap -0.195 to -0.127, far luma -0.138 to -0.110; pavement in ref_d is sun-blasted 0.794, gap -0.575).

## 3. AA on foot, real player controller not emulated steps (`build/research/sc_r24_walk.cjs`, `r24_walk.py`, table `shots/r24_evidence_walk.png`, frames `shots/r24_evidence_walk_frames_a.png`, `_b.png`, `shots/r24/walk/`)

First person (KeyV), 13:00 clear, position (210.9, 33.5), yaw 180, pitch 2, real key events held for the run, real `updatePlayer` -> round 15 locomotion. Software GL runs below 30 fps, so the simulation step is locked to `1/30 s` per update (`window.__vh24dt`); the speed hook (`window.__vh24Speed`) scales the round 15 walk speed; measured ground speed comes from the logged position (start to end of each 4-frame series). Frames: Standard 1280 x 720, Clean 1920 x 1080 (region scales x1.5). Region (180, 30, 920 x 350), mask from frame 1, pairs 1-2, 2-3, 3-4. "hf" = high-frequency edge residual x1000 (lower is better), "raw" = frame-to-frame difference x1000, "MC" = motion-compensated residual x1000.

| series | TAA off hf | TAA on hf | change | MC off | MC on | measured speed (m/s) |
|---|---|---|---|---|---|---|
| Standard forward 2 m/s | 72.65 | **35.03** | -51.8 % | 114.88 | 46.43 | 1.82-1.90 |
| Standard sideways 2 m/s | 66.81 | **39.79** | -40.4 % | 70.52 | 56.07 | 4.07-4.15 (turn slide, 2.5 px = 0.066 m = 2 m/s) |
| Standard strafe 1 m/s | 71.14 | **40.48** | -43.1 % | 56.50 | 40.82 | 0.91 |
| Clean forward 2 m/s | 59.41 | **38.26** | -35.6 % | 62.59 | 67.13 | 1.82-1.97 |
| Clean sideways 2 m/s | 66.39 | **33.38** | -49.7 % | 73.67 | 64.98 | 3.88-4.42 (turn slide, 1.75 px) |
| Clean strafe 1 m/s | 59.95 | **39.84** | -33.5 % | 64.46 | 40.02 | 0.91-0.95 (TAA off run 2.52-2.55, diagonal) |

Honest notes: the "sideways" series turns the camera 90 degrees (KeyD) and round 15 adds a pivot-foot push during the turn, so the logged speed is 3.9-4.4 m/s, not 2 m/s; the frame shift at facade depth is 2.5 px (Standard) / 1.75 px (Clean) = 2 m/s. The Clean TAA-off strafe run moved diagonally at 2.55 m/s (series frames exist; only the TAA-on run matches 0.91 m/s). Standard TAA-off forward speed is not in the log (cut by timeout; frames exist). Clean forward MC residual is worse with TAA on (+7.3 %). Fast pan still loses (known loss, not changed this round).

## 4. Low tier cut and all-tier budget, same probe (`sc_r22_probe_d.cjs`, software GL, 4 s rAF; table `shots/r24_evidence_budget.png`; log `build/logs/r24_probe.out`, `r24_fin.out`)

Cut (`lowTrim`, in `round24.js` `lowTick()`): on the low tier only, hide the `r15-yard` prop group (35 meshes) and the beach-crowd roots past world x 214.2 and ped impostors past 40 m; the last two removed 0 calls on the probe view (multi-part skinned bodies counted there belong to mission actors in unnamed groups, not beach crowd).

| tier | calls | single-frame | budget | headroom | tris | fps |
|---|---|---|---|---|---|---|
| low (v3.4.0) | **297** | 295 | 514 | **+217** | 563,928 | 0.75 |
| low (v3.3.0 live, same probe) | 332 | - | 514 | +182 | - | - |
| medium | 413 | 411 | 631 | +218 | 993,815 | 1.00 |
| high | 546 | 545 | 590 | +44 | 1,331,267 | 0.75 |
| ultra | 553 | 552 | 914 | +361 | 1,366,334 | 0.75 |

Fresh high tier, new run (`r24_fin.out`, first frames, start view): Standard fps **0.75**, 363 calls, 617,917 triangles, 1,650 textures; Clean fps **0.50**, 363 calls. The higher call counts in the probe rows above are the same probe after the earlier tiers already streamed the scene; both are reported. The Update 24 note "(+7)" for low was a dev-build reading; the shipped v3.3.0 probe read 332.

## 5. Not proved

- ref_c (dusk corner) got worse (+5.13 MAD); the sky saturation gap grew (+0.42 to +0.52).
- ref_b sky R/G is 1.19 against 1.86; ref_a mid buildings now read +0.13 too bright; ref_b pavement luma +0.089; ref_a street luma +0.086.
- Clean TAA forward MC residual worse (+7.3 %); sideways series speeds include the round 15 pivot-foot slide; one Clean TAA-off strafe run went diagonal.
- Walking uses fixed 1/30 s simulation steps in software GL, not a real-time 30 fps run.
- Beach-crowd and far-impostor low-tier passes removed nothing on the probe view.
- fps figures are software GL only; Windows GPU frame rate and the Windows build were not run this round.

---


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

---

# Update 22 (v3.1.0) - "The picture and the crowd": evidence

Built from v3.0.0 (Update 21). Ship file: `ViceHarbor-Windows-x64.zip`, **219,494,592 bytes** (209.3 MiB), SHA-256 `69f19e81c40ca45eb32abdd4eecbbe958a6592eed0980a6ea90c5aaf298c4eec` (built by `node tools/build-desktop.cjs`, checked against the live file after upload). Every picture here comes from the Electron app on the software renderer (SwiftShader, no GPU) at 1280x720, 100 percent resolution scale. Electron was driven by `tools/r3.cjs` with the scripts listed at the end.

## 1. Image quality

### What changed
- `public/round21.js`: a temporal anti-aliasing pass (TAA) right after the scene render. The camera projection gets 16 Halton(2,3) sub-pixel jitter steps; the history is reprojected with depth (un-jittered view-projection matrices); the history is clamped to the 3x3 neighbourhood of the current frame (0.22 of the range); a cut resets the history (no history, camera moved more than 2.5 m, view direction dot below 0.992, scene change); the history ping-pongs in half-float targets; the result is blended at alpha 0.20 and FXAA runs after it. 2 extra draws when on (TAA + copy), 1 when off.
- Far haze (`hazeTick`): clear-weather fog density is held at 0.00261 (Update 21 about 0.0015) and never reduced in rain or dusk. It is not removed at distance.
- R18 strip movers now wrap at 70 m outside the strip (was 16 m).

### Proof: 1:1 crops, same camera, same frozen frame
Before = FXAA only (Update 21 path, TAA off). After = TAA + FXAA. Picture: `shots/r21_evidence_aa.png` (1:1, 480x270 crops from the same frames).

| crop (1:1, 480x270) | edge noise before | edge noise after | change | edge gradient before | edge gradient after |
|---|---|---|---|---|---|
| balcony railings and fire escape | 37.13 | 42.75 | **+15.1 %** | 158.1 | 170.2 |
| palm head and wires | 38.71 | 36.86 | -4.8 % | 156.6 | 147.9 |
| OCEAN VIEW neon tubes | 47.27 | 49.60 | **+4.9 %** | 202.3 | 206.9 |
| hotel roofline and cornice | 39.56 | 39.42 | -0.4 % | 162.3 | 161.9 |

Edge noise = mean |luminance - 3x3 mean| on edge pixels (gradient above 0.06) x1000. Edge gradient = mean gradient on the same pixels (sharpness check: it must not fall by much).

### Proof: slow pan
5 frames, camera yaw advances 0.45 degrees per frame (about 14 px per frame; a slow walk/turn). Script `sc_r21_aa_pan.cjs`, pictures `shots/r21_evidence_pan.png`.

| pan (palm head and wires) | raw edge flicker | motion-compensated edge flicker |
|---|---|---|
| FXAA only | 69.41 | 53.45 |
| TAA + FXAA | 66.91 (-3.6 %) | 48.27 (**-9.7 %**) |

Flicker = mean |frame_t - frame_{t-1}| on edge pixels x1000; motion-compensated = frames aligned by phase correlation (shift 4 px in x each step), then the high-pass difference on mutual edge pixels.

### What is NOT proved here
- The still-frame noise number fell on 2 of 4 crops only. On the railings and the neon tubes it rose (sharper edges with residual sub-pixel aliasing), and single-pixel overshoot counts rose too. TAA keeps edges sharper; it did not make the still crops numerically cleaner everywhere.
- The slow-pan gain is small (-9.7 %). Stair-steps are still visible at 1:1 on high-contrast diagonals.
- Resolution scaling: the screenshots are taken at 100 percent (`photoRes(1)` restores the base pixel ratio). Scaling below/above 100 percent was not re-measured in this round.

### Draw distance fade at 300 m
Fog is FogExp2: haze = 1 - exp(-(density * d)^2) with density 0.00261:

| distance | 100 m | 150 m | 200 m | 300 m | 400 m |
|---|---|---|---|---|---|
| v3.1.0 haze | 6.6 % | 14.2 % | 23.8 % | **45.8 %** | 66.4 % |
| v3.0.0 haze (0.0015) | 2.2 % | 5.0 % | 8.7 % | 18.3 % | 30.2 % |

Picture: `shots/r21_far300_day.png` (camera at the south end of Ocean Drive looking north; the strip ends at 152 m and reads through the haze; the far city beyond it sits in 30-45 percent haze). Limitation: the strip is 152 m long, so the 300 m number is the fog curve applied to the far city, not 300 m of strip geometry.

## 2. Crowd and traffic

### What was added (`public/round21crowd.js`, joins the R18 strip actors on high and ultra)
48 new people (21 moving, 27 posed) on top of the 36 R18 strip actors = 84 in the world:

| behaviour / pose | count | notes |
|---|---|---|
| walking groups | 3 groups (7 people) | walk together, talk heads turn |
| couples | 3 (6 people) | walk arm in arm, close |
| zebra crossers | 4 | two crossings (z 24 and z 86) |
| joggers | 2 | walk-run along the promenade |
| bench sitters (sit, sitback, sitphone) | 10 | 5 benches on the promenade |
| cafe sitters (sit, sitcross, sitphone) | 4 | tables at the Ocean View cafe |
| leaners (lean, leanwall) | 5 | sea wall and shopfront wall |
| road workers (shovel, hail) | 3 | cones and a roadworks board |
| vendor | 1 | new cart with umbrella |
| bus stop queue (wait) | 3 | new shelter (frame, glass, sign) |
| photographers (photog) | 2 | at the railing, facing the beach |
| queued / double-parked cars | 7 | at the lights and the kerb; brake lights on |
| extra moving cars | 3 | join the 9 R18 movers |

11 poses in total: sit, sitback, sitcross, sitphone, lean, leanwall, photog, shovel, hail, vendor, wait. 7 merged props (bus stop frame, glass, sign; cart; cart umbrella; cones; roadworks board). The pose layer re-applies bones every tick while frozen and R20's gait layer skips these actors (`noGait`).

### Numbers: actors and cars inside the camera frustum (high tier, frozen frame, `__game.r21.crowdCount()`)
Camera: Ocean Drive road at 13.0 h, 17.55 h, 21.6 h; and the 300 m road view (15.0 h). Pictures: `shots/r21_evidence_crowd.png`, `shots/r21_crowd_day.png`, `r21_crowd_sunset.png`, `r21_crowd_night.png`, `r21_far300_day.png`.

| view | actors | of which R18 / new | moving / posed | kids | cars | queued | parked R18 | moving R18 |
|---|---|---|---|---|---|---|---|---|
| Ocean Drive day (13.0 h) | **69** | 33 / 36 | 17 / 19 | 2 | **30** | 7 | 14 | 6 |
| Ocean Drive sunset (17.55 h) | **69** | 33 / 36 | 17 / 19 | 2 | **30** | 7 | 14 | 6 |
| Ocean Drive night (21.6 h) | **67** | 33 / 34 | 15 / 19 | 2 | **30** | 7 | 14 | 6 |
| road view toward 300 m (15.0 h) | 56 | 31 / 25 | 10 / 15 | 0 | 23 | 4 | 11 | 6 |
| ref_a preset (16.9 h, close framing) | 19 | 12 / 7 | 3 / 4 | 0 | 13 | 3 | 7 | 3 |

Kinds in the day view: sunbather 6, walker 5, stander 22, gwalk 12, cross 4, jog 1, sitter 10, leaner 5, worker 3, photog 1. Draw calls inside the camera frustum are counted even if a body is partly hidden behind a car.

### What is NOT proved here
- Low and medium tiers do not show the 48 new actors (R18 `maxA` 12 and 34, all original actors). The new crowd and the 7 queued cars are high/ultra only.
- The new cars are queued/stationary at the lights; they do not drive off when the light changes (the base traffic lights are not simulated for them).
- Seated, leaning and hand poses are static bone poses; no IK contact on seats, tables or railings. Walk groups and couples move in a straight line; they do not steer around obstacles.

## 3. Post and colour

### What changed
- Own bloom: bright pass (threshold 0.86, knee 0.16) -> 2 blur passes at half resolution -> additive composite (strength 0.42, radius 1.0). 4 draws replace the 11-draw UnrealBloom pass; it only acts on light sources above the knee.
- Finish pass (last): filmic S-curve (contrast 0.22), black point toe 0.012, saturation 1.05, colour-keeping highlight shoulder at 0.80 (luminance compresses, chroma is kept), vignette 0.34.
- A "before" state reproduces the Update 21 path (old bloom, no shoulder, no finish, no TAA, base fog) on the same frozen frame and camera.

### Pictures: `shots/r21_evidence_post.png`
Rows: the sun over the city at 17.35 h (elevated camera over the beach), the shaded hotel shopfront corner at 13.0 h, the Ocean View neon at 21.4 h. Before left, after right.

| shot | bright pixels (> 0.82 lum) | colour of bright pixels (mean saturation) | white-clipped pixels (all channels > 0.94) | darkest 5 % luminance | pixels below 0.02 | p99 luminance |
|---|---|---|---|---|---|---|
| sun, before | 310,640 | 0.0714 | 0 | 0.1087 | 1 | 0.877 |
| sun, after | 308,319 | **0.0794 (+11.2 %)** | 0 | **0.0893** | 4 | 0.878 |
| shaded corner, before | 49,032 | 0.1415 | 0 | 0.0419 | 0 | 0.859 |
| shaded corner, after | 48,580 | 0.1412 | 0 | **0.0369 (-11.9 %)** | 0 | 0.859 |
| neon, before | 40,822 | 0.0973 | 0 | 0.0056 | 96,482 | 0.864 |
| neon, after | 35,627 | **0.1073 (+10.3 %)** | 0 | **0.0020** | 159,499 | 0.861 |

Reading: highlights keep more colour (sun +11 %, neon +10 %), the top of the range does not clip (p99 unchanged, 0 white-clipped pixels), the dark end is not washed out (darkest 5 % falls 12-18 %, and 65 % more neon-night pixels reach true black). The shaded corner shot is the recessed hotel frontage with open doorways at midday; a true room interior was not re-shot this round (interiors need the gameplay path).

### Five reference presets re-shot (high tier, frozen, same cameras as Update 21)
Pictures: `shots/r21_evidence_refs.png`; single frames in `shots/r21/r21_ref_a.png`, `r21_ref_b.png`, `r21_beach_day.png`, `r21_beach_sunset.png`, `r21_beach_night.png`.

| preset | camera / hour | MAD vs GTA VI reference v3.0.0 | MAD v3.1.0 | change | draw calls (reset + 1 render) | triangles | actors / cars in frame |
|---|---|---|---|---|---|---|---|
| ref_a | Ocean Drive, 16.9 h | 80.26 | 80.38 | +0.12 | 857 | 1,886,600 | 19 / 13 |
| ref_b | Ocean View front, 21.4 h | 62.81 | 63.53 | +0.72 | 902 | 2,131,615 | 37 / 19 |
| beach_day | beachfront strip, 12.5 h | - (no GTA ref) | - | - | 780 | 1,946,351 | 63 / 24 |
| beach_sunset | beachfront strip, 17.35 h | - (no GTA ref) | - | - | 786 | 1,941,219 | 63 / 24 |
| beach_night | beachfront strip, 21.5 h | - (no GTA ref) | - | - | 782 | 1,901,008 | 63 / 23 |

Honest result: MAD got slightly worse on both reference pairs (+0.12 and +0.72, 0-255 scale). The frames changed content (queued cars, parked cars, new people) and gained haze and TAA; the post chain was not tuned against the MAD number. The other three presets have no GTA VI reference frame, so no MAD is reported for them.

## 4. Budget

Same probe as Update 21 (`sc_r21_probe2.cjs` = `sc_r20_probe2.cjs`): three reference shots, `refEnd()`, start view, `setQuality(tier)`, 1.8 s, 4 s of rAF frames, read `__game.renderInfo()`. Log: `build/logs/r21_probe2e.out`. Table image: `shots/r21_evidence_budget.png`.

| tier | budget | v3.0.0 probe | **v3.1.0 probe calls** | inside | triangles | single frame calls (probe3) | single frame triangles | fps |
|---|---|---|---|---|---|---|---|---|
| low | 514 | 327 | **327** | yes | 503,604 | 334 | 534,556 | 1.25 |
| medium | 631 | 599 | **400** | yes | 1,004,094 | 401 | 793,008 | 1.0 |
| high | 590 | 619 (29 over) | **535** | yes, 55 under | 1,348,463 | 541 | 1,184,082 | 0.75 |
| ultra | 914 | 676 | **545** | yes | 1,403,654 | 542 | 1,215,345 | 0.75 |

**The budget holds at all four tiers.** High is 535 against 590 (was 619): 84 under v3.0.0. Single-frame check (`sc_r21_probe3.cjs`, `r21_probe3b.out`; v3.0.0: 324 / 644 / 636 / 659).

Where the calls went (high tier, `__game.r21.breakdown()` at ref_a, reset + one render per step, log `r21_budget1.out`):
- one 4-draw light bloom replaces the 11-draw UnrealBloom pass (-7); TAA adds 2 when on;
- every strip actor in view uses the single-draw close body: 84 actors (R18 + new) at 1 colour draw + 1 shadow draw inside 14 m, instead of 8-10 skinned meshes each; actors behind the camera draw nothing; close bodies are pre-built once when the crowd is created, one per tick after that (max 8);
- R18 parked cars follow the strip range; R18 movers and queued cars are culled at 95 m (before, "isTraffic=false, isParked=false" cars were drawn at any distance, which is what pushed ultra to 950 in the first probe run);
- city people use the single-draw close body out to 17 / 26 / 30 m (medium / high / ultra) instead of the 8-10 draw rig band, impostor beyond;
- close-body shadows only inside 14 m.

Full reference views on high are heavier than the probe (GTAO is on at high and ultra): ref_a 857 calls / 1.89 M triangles, ref_b 902 / 2.13 M, beach_day 780 / 1.95 M; crowd day view 807 / 2.25 M with 69 actors and 30 cars in frame. GTAO alone was 142 calls at ref_a. This is stated plainly: the probe budget holds, the full strip view draws more than the probe.

## Reproduce
- R21 module: `public/round21.js` (TAA, bloom, finish, haze, view/compare/series/count/breakdown debug). Crowd: `public/round21crowd.js`. Wiring: `public/game.js` (R21 ctx, tick, APP_VERSION 3.1.0); `public/round19.js` (actor LOD, city ped LOD, shadow range); `public/round18.js` (maxA 12 / 34 / 999, mover wrap, extra movers, staged parked cars); `public/round20.js` (noGait skip).
- Scripts: `sc_r21_aa_a.cjs`, `sc_r21_aa_b.cjs`, `sc_r21_aa_neon.cjs`, `sc_r21_aa_pan.cjs`, `sc_r21_final1.cjs` (5 presets), `sc_r21_final2.cjs` (crowd views + 300 m road), `sc_r21_final3.cjs` (post pairs), `sc_r21_probe2.cjs`, `sc_r21_probe3.cjs`, `sc_r21_budget.cjs`, `sc_r21_diag4.cjs`, `sc_r21_diag5.cjs`, `sc_r21_diag6.cjs`; metrics `r21_metrics.py`; evidence composer `mk_r21_evidence.py`.
- Logs: `build/logs/r21_*.out`; build summary `build/logs/r21_build.out`.
- Pictures: `shots/r21_evidence_aa.png`, `r21_evidence_pan.png`, `r21_evidence_post.png`, `r21_evidence_crowd.png`, `r21_evidence_refs.png`, `r21_evidence_budget.png`, `r21_evidence_aa_table.png`, and the individual frames in `shots/r21/`.
