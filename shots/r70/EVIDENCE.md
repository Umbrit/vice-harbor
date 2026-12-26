# Round 70 (Update 71) - v3.50.0 evidence

Base: v3.49.0 (Update 70 / Round 69, `shots/r69/numbers.json`); R67 = v3.47.0, R68 = v3.48.0. Date: 2026-12-26. Camera locked: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No camera gate, no hiding, no scaling, no post overlay, no screen-locked lookup, no gated card. Every number below is from a rendered frame of the shipped code (`shots/r70/frames/r70f*`).

## What changed at source (four edits + version)

1. Step 1 near right (`public/round18.js`): the night-street neon streak that crosses the road under the bag actor, mesh `r43-streak-merged` (R43 merge of the R18 ground streak/pool quads; additive quad over `r18-road`), `addStreak(201.4, 61, 1.8 x 26 m, z 48..74)`: colour `0xff6bb8` @ 0.22 -> `0xff9a5c` @ 0.18. Geometry, opacity and the actor `r32-actor-bag` are unchanged; the road mesh was not moved or covered.
2. Step 2 OCEAN old box (`public/round39.js`, `signTex`): the A glyph (glyph 2) is drawn to the reference baseline (row 273.5, 31 px tall, same as the N) instead of row 281.6, and one lit fascia rect is drawn on the wall under it `[203, 273.6, 228, 283, alpha 0.8, litA]`; the `A70` flag shortens A + adds the rect in one place (R69 state behind `window.__r70AOld`).
3. Step 3 car red lamp (`public/round32.js`): `r32-hero-lamp-clusters` (two flat `MeshBasicMaterial` slabs `r32-lamp-cluster` #b17e7c, 0.42 x 0.045 m at local x -0.83/0.99, y 1.135/1.070, z -2.392) removed; replaced by one textured lens quad `r70-lamp-lens` (512x256 canvas, local x -1.08..-0.58, y 1.005..1.195, z -2.404; material `r70-lamp-lens-mat`, toneMapped false, colour (1.15, 1.00, 0.95)).
4. `public/game.js`: APP_VERSION 3.50.0. No other source file changed.

## Does the fresh unzip reach the menu?

Yes: the zip served at https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip was downloaded to a fresh folder (build/r70/fresh), sha256 matched the built zip, unzipped, and its resources/app tree launched in Electron 45.8.2: the menu opened unlocked with version v3.50.0 and "Click to play"; clicking it loaded game.js and the city rendered (overlay hidden, player at spawn, HUD live), no lock text, no console errors. The Windows .exe itself cannot run on Linux (no wine).

| check | value |
|---|---|
| url | https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip |
| zip_bytes | 223197997 |
| zip_sha256 | c32a4e8bf59983ad9e7ce26ebbc005f7e0c794fd4a23b77cb6134d8159b755f9 |
| sha_match | True |
| unzipped_to | build/r70/fresh/ViceHarbor-Windows-x64 |
| exe_note | ViceHarbor.exe is a Windows binary and cannot run on this Linux VM (no wine); the fresh-unzip resources/app tree was copied 1:1 over the Electron 45.8.2 Linux harness and that app was launched. |
| window | viceharbor://game/index.html |
| ready_ms | 35600.0 |
| ready | True |
| go | Click to play |
| version | v3.50.0 |
| lock_text | False |
| game_js | {'ingame_ready': True, 'game': True, 'player': {'x': 7.5, 'y': 0, 'z': 12, 'inCar': False, 'money': 500}, 'hud': '$500 Bank $0 Harbor P9 · 12 / 48 ☆☆☆☆☆ 10:00 DOWNTOWN F ente', 'overlayDisplay': 'none'} |
| errs | [] |

## Pairs (1280 and 640, four reference frames) - ruling 2 one-sided window

| res | pair | R67 | R68 | R69 | R70 | delta vs R67 | not worse than R67+0.20 | delta vs R69 |
|---|---|---|---|---|---|---|---|---|
| 1280 | ref_a | 72.499 | 72.497 | 72.504 | 72.498 | -0.001 | yes | -0.006 |
| 1280 | ref_b | 38.892 | 38.848 | 38.806 | 37.641 | -1.251 | yes | -1.165 |
| 1280 | ref_c | 49.207 | 49.204 | 48.701 | 48.703 | -0.504 | yes | +0.002 |
| 1280 | ref_d | 62.740 | 62.733 | 62.739 | 62.739 | -0.001 | yes | +0.000 |
| 640 | ref_a | 70.905 | 70.912 | 70.915 | 70.912 | +0.007 | yes | -0.003 |
| 640 | ref_b | 37.954 | 37.943 | 37.899 | 36.794 | -1.160 | yes | -1.105 |
| 640 | ref_c | 48.556 | 48.573 | 48.090 | 48.103 | -0.453 | yes | +0.013 |
| 640 | ref_d | 60.992 | 60.857 | 60.851 | 60.861 | -0.131 | yes | +0.010 |

Ruling 2 (one-sided): no reference pair worse than R67 by more than 0.20 -> all eight ok: **True**; an improvement never fails (pairs that got better than R67 are ok). Whole-frame MAD guard (must not rise at 640 or 1280 vs R69): whole1280 37.641 (R69 38.806, -1.165); whole640 36.794 (R69 37.899, -1.105) -> 1280 not above R69: True, 640 not above R69: True. The other six pairs vs R69 (not gates, launch noise): 1280 ref_a -0.006, ref_c +0.002, ref_d +0.000; 640 ref_a -0.003, ref_c +0.013, ref_d +0.010.

## Gates (1280 ref_b final frame)

| gate | R69 | R70 | target | verdict |
|---|---|---|---|---|
| band | 47.72 | 47.71 | <= 47.72 | ok |
| blue rows 246-302 | 51.77 | 51.77 | <= 51.77 | ok |
| tower region | 32.73 | 32.72 | <= 32.73 | ok |
| strict grid | 12/24 | 12/24 | 12/24 | ok |
| blue-glass 760-940 | 42.79 | 42.79 | <= 42.79 | ok |
| road bottom-right | 14.46 | 12.45 | <= 14.46 | ok |
| centre building 480-640 | 34.90 | 34.89 | <= 34.89 | ok |
| OCEAN VIEW sign region | 31.04 | 30.87 | <= 31.04 | ok |
| hotel wall upper | 56.42 | 56.42 | <= 56.42 | ok |
| hotel wall mid | 41.72 | 41.68 | <= 41.72 | ok |
| near right 960-1280,360-720 | 29.50 | 28.59 | <= 29.48 | ok |
| blue box mean R | 106.2 | 106.3 | 90.2-114.2 (+/-12 of 102.2) | ok |
| blue box mean G | 113.3 | 113.3 | 102.0-126.0 (+/-12 of 114.0) | ok |
| blue box mean B | 190.6 | 190.6 | 178.8-202.8 (+/-12 of 190.8) | ok |
| blue box MAD | 49.61 | 49.56 | <= 49.61 | ok |
| old box mean R | 196.9 | 196.9 | 195.1-207.1 | ok |
| old box mean G | 102.6 | 102.5 | 92.6-102.6 | ok |
| old box mean B | 131.8 | 131.8 | 125.0-135.0 | ok |
| old box MAD | 31.04 | 30.87 | <= 30.00 | MISS |
| old box peak | (234, 220, 229) | (234, 220, 229) | <= 240 | ok |
| halo: px changed >3 outside halo (in-launch A/B, whole frame) | - | 0 | 0 | ok |

Blue box thirds (x760-800 / 800-840 / 840-880): L (117.7, 122.8, 202.4) M (134.5, 139.2, 204.0) R (66.6, 78.0, 165.5) vs reference L (118.6, 126.8, 202.6) M (99.3, 118.6, 208.3) R (48.0, 60.7, 161.4).

## Step 1 - near right at source (ruling 1: actor stays, fix the road and paving)

- Mesh changed: `r43-streak-merged` (additive merged ground streak quad, `round18.js`, created by the R43 merge of the R18 neon streak/pool quads; it lies over the wet road `r18-road`). The quad that crosses the road under `r32-actor-bag` is `addStreak(201.4, 61, 1.8 x 26, 0xff6bb8, 0.22)` (x 200.5-202.3, z 48-74). Its colour was the purple defect: additive pink (255,107,184) @ 0.22 over the dark road gave the magenta wash seen in R69.
- Change: same quad, same size, same position, same opacity; colour `0xff6bb8` -> `0xff9a5c`, opacity 0.22 -> 0.18. `r32-actor-bag` at (201.05, 67.95, yaw 0.5, pose bag) is untouched; nothing was moved to cover the road.
- Rendered (1280 ref_b): near right 29.50 -> **28.59** (gate <= 29.48, met), road bottom-right 14.46 -> **12.45** (gate <= 14.46), centre 34.90 -> **34.89** (gate <= 34.89), whole frame 38.806 -> 37.641.
- Pixel patch before/after, road + paving under the actor, x1140-1280 / y580-720 mean: R69 [30.3, 11.8, 30.4] (purple: R and B above G) -> R70 [25.6, 15.9, 15.6] -> reference [28.2, 21.9, 19.7]. Crop: `build/r70/crop_nearright_ref_r69_r70.png` in the workspace (ref top, R69 middle, R70 bottom); the magenta wash under the tote is gone and the paving reads warm brown like the reference.
- Trials (in-launch, R69 build + lens v1): t0 baseline nearRight 29.50 / roadBR 14.46 / whole 38.504; streak off 30.02 / 15.91 (the bare road there reads (4.6, 8.6, 14.0) vs ref (28.2, 21.9, 19.7): a streak is needed, only its colour is wrong); pink 0xff6bb8 @0.13 28.99 / 13.46 (still magenta (19.2, 10.6, 23.4)); 0xffb070 @0.22 28.72 / 12.63 (patch (31.0, 21.2, 17.4)); 0xffa060 @0.16 + near taper 0.35 29.07 / 13.71 (too dim (13.4, 12.1, 14.8)); 0xff9a5c @0.18 **28.59 / 12.45** kept; + second warm streak s3 (204.4, 62.5) @0.10 28.59 / 12.45 but tower 32.74 (+0.01), no gain, rejected.

## Step 2 - OCEAN old box at source under the halo rule (ruling 3: gate stays MAD <= 30)

- Halo = old box (160, 232, 400, 295) + 24 px each side = x136-424, y208-319. Inside the halo: any number of changed pixels. Outside the halo: zero pixels may change by more than 3 levels (all channels, whole 1280x720 frame), proven in-launch (same launch, same camera, R70 state vs R67 state: `r70h_onA` vs `r70h_offA`).
- What changed at source (`round39.js` `signTex`, same `r63-sign-quad` canvas): the reference A ends at row 273.5 where R69 drew it to 281.6; R70 shortens the A leg/counter to the reference outline (31 px, same as the N and the reference extents A 242-273) and adds one lit wall rect under the shortened A (rows 273.6-283, x 203-228, alpha 0.8, palette key litA). No material gain, no overlay, no post-process.
- Rendered (1280 ref_b): old box MAD 31.04 -> **30.87** (gate <= 30.00: **MISS**), mean (196.9, 102.5, 131.8) (window 195.1-207.1 / 92.6-102.6 / 125.0-135.0), peak (234, 220, 229) (<= 240). R69 mean was (196.9, 102.6, 131.8), peak (234, 220, 229).
- Halo A/B (in-launch): inside halo 3681 px changed >3; outside halo **0 px** over the whole frame. R67 state read old box mean (194.1, 98.8, 129.1). Camera-B parallax frame: changed-pixel bbox moved from x[148, 391] to x[77, 360] (officer-side/nearer left edge -71 px, predicted -66.8; sign-side right edge -31 px, predicted -32.3), centroid -76.2 px; at camera B 1220 px of the changed set fall inside the fixed screen halo rect and 1983 px outside - the edits are world-space on the sign, not screen-locked.
- Step 2 gate: old box MAD <= 30 is a **KNOWN MISS at 30.87** (R69 31.04, improvement -0.17); all other Step 2 conditions met (halo outside 0 px, means inside windows, peak <= 240, parallax proven).

### R70 old-box trials (in-launch, old box MAD on the exp frame)

| trial | change | old box MAD | note |
|---|---|---|---|
| y3 | sign group y +0.03 m (~2.2 px up) | 33.67 | worse; rejected |
| y5 | sign group y +0.05 m | 35.48 | worse; rejected |
| ym3 | sign group y -0.03 m | 32.53 | worse; rejected |
| y0 | sign group y 1.50 (R69 position) | 31.04 | reference row for the y trials |
| c0 | lens v1 with the two slabs removed (R70 lamp quad, dark surround) + A glyph shortened to row 273.5 (A70) + tW streak | 30.96 | carR 60.65 -> 39.97, oldBox 31.04 -> 30.96; hero car 30.35; kept |
| cA | same launch, A glyph R69 polygons (window.__r70AOld) | 31.05 | A70 measures -0.09 on the old box |
| d0 | lens v2 (maroon surround, pink-white rim, pink left field, cream core, material colour 1.15/1.00/0.95) | 30.96 | lamp zone mean (159,103,104) vs ref (168,108,99); carR 39.97 -> 35.15, hero 28.88; kept |
| oL1 | d0 + lit wall rect under the shortened A: [203,273.6,228,283, 0.8, 'litA'] | 30.87 | old box 30.96 -> 30.87; KEPT (Step 2 best), still above the 30.0 gate |
| oL2 | d0 + lit rect under A key 'a2' 0.8 | 30.90 | rejected |
| oL3 | d0 + lit rect under A key 'litC' 1.0 | 31.11 | rejected |
| oL4 | d0 + litA under A + litA top-left rect [160,232,200,241] 0.8 | 31.20 | rejected |
| oL5 | d0 + c5 0.6 under A + c5 top-left + litB [200,232,400,246] 0.5 | 35.35 | rejected |
| final | lens v2 + A70 + litA rect, det 1280 ref_b frame | 30.87 | shipped |

R69 trials carried over (build/r69/trials.json, 26 rows): sign geometry dy +0.03/+0.05/-0.03 m all worse (33.67 / 35.48 / 32.53); SIGN_GAIN R 3.2-3.8 worse (31.56 / 32.26 / 33.04); red rect alpha 0.32 / 0.46 worse (31.50 / 32.01); officer lift R 1.15 or G/B removal leaked outside the halo; all four R69 near-right fixes of the sign were rejected. What remains on the old box: the wall under the letters still reads ~10-16 low in R over x310-400 and the officer zone x160-200 is 42.2 MAD.

## Step 3 - largest remaining gap outside the gates (1280 ref_b): car red lamp

- Region: the hero car red tail-lamp block, screen x400-560, y370-430. In R69 it read MAD 84.19 - the largest block error outside the held gates (hero car region 38.0).
- What drew it: `r32-hero-lamp-clusters`, two flat untextured `MeshBasicMaterial` slabs (`r32-lamp-cluster`, colour #b17e7c, 0.42 x 0.045 m) at local (-0.83, 1.135, -2.392) and (-0.83, 1.070, -2.392). They read as two salmon planks, not a lens.
- Fix at source (`round32.js`): slabs removed (kept behind `window.__r70LampOld` for the A/B); one textured lens quad `r70-lamp-lens` on the same lamp face (local x -1.08..-0.58, y 1.005..1.195, z -2.404; 512x256 canvas, material `r70-lamp-lens-mat`, toneMapped false, colour (1.15, 1.00, 0.95)). The lens outline (wedge with rounded left end, white-pink rim, pink left field, cream-white core) was traced from the reference lens in camera space via unprojection; surround maroon.
- Rendered (1280 ref_b): car red lamp 84.19 -> **36.01** (hero car region 38.00 -> **29.09**; plate region 79.23 unchanged; all held gates in the table above stand). Lamp zone mean colour (159, 103, 104) vs ref (168, 108, 99). Crop: `build/r70/crop_carlamp_ref_r69_r70.png` in the workspace (ref top, R69 middle, R70 bottom).
- Trials (in-launch): R69 slabs carR 84.19; v1 (slabs removed, flat dark surround + pale lens, lamp mean (127, 115, 88)) carR 39.97, hero 30.35; v2 (maroon surround, pink-white rim, pink left field, cream core, material colour 1.15/1.00/0.95) carR **35.15**, hero 28.88; det frame (after the surround was darkened to #5e4452/#4c3442/#3e2a36 and the litA sign rect baked) carR 36.01, hero 29.09.

## Step 4 - held gates and census

| run | meshes | instances | calls | tris | groups | lampN | fc_max | frameInfoCalls | signature |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 2 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 3 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 4 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 5 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 6 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 7 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 8 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 9 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 10 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |

Identical: True; signatures {'144bee9b99d1ed47': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]}; calls 194; max frame calls 381 and max frameInfoCalls 265 (limit 530). 

## Likeness / progress

Scale (kept from R68/R69 so the series stays consistent): closeness = 100 x (1 - whole-frame MAD / 255) on the locked-camera 1280 ref_b frame. R69: 84.78% (whole 38.806). R70: **85.24%** (whole 37.641, +0.46 points). At 640: 85.57% (R69 85.14%). The 48% figure quoted in earlier rounds comes from an older scale whose formula is not in the records; this report keeps the R68/R69 scale (formula above) and that scale stays fixed from now on.

## Delivery

APP_VERSION 3.50.0 (`public/game.js`). Zip rebuilt at level 6: 223,197,997 bytes (212.9 MiB), sha256 `c32a4e8bf59983ad9e7ce26ebbc005f7e0c794fd4a23b77cb6134d8159b755f9`. Served zip: HTTP 200, 223,197,997 bytes, sha256 `c32a4e8bf59983ad9e7ce26ebbc005f7e0c794fd4a23b77cb6134d8159b755f9`, served match: True. Download page: HTTP 200, Update 71 spans present: True. Upload relay removed: HTTP 404.

Changed files: `public/game.js` (APP_VERSION 3.50.0), `public/round18.js` (R70 Step 1 streak colour 0xff9a5c @ 0.18), `public/round32.js` (R70 Step 3 `r70-lamp-lens` quad replaces `r32-hero-lamp-clusters` slabs), `public/round39.js` (R70 Step 2 A70 glyph + litA wall rect), `public/download/index.html` (Update 71), plus R70 research scripts under `build/research/` (r70_*, sc_r70_*, mk_r70_*).

Evidence files on main: `shots/r70/numbers.json`, `shots/r70/EVIDENCE.md`, `shots/r70/frames/*` (final det frames at 1280 and 640, halo A/B + parallax frames), `shots/r70/launch_*.png`.
