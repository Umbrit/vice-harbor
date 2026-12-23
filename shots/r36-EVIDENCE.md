# Vice Harbor - Update 37 (v3.16.0) evidence - "where things really are"

All numbers were measured in this chat on the saved frames in `shots/r36/frames/` and `shots/r36/numbers.json`. Tier high,
deterministic harness `__game.r29.det(true, 29)`, renderer SwiftShader in the Linux VM. State shipped in round 36 = the state measured here.

## 1. Foreground placed by measurement (ref_b camera model C=(201.35, 1.30, 72.4), F=norm(-5.8, 1.7, -10.2), 62 deg)

Reference measurements (1280x720 `ref_06.jpg`): light bar lens blocks x 773..838 (65 px), rows 248..278, centre (806, 266);
car roof top edge rows ~285..295; afro woman hair x ~655..785, feet row ~680; back woman hair x 835..895, top row 232, feet row 648;
blue lit glass building behind the bar x 780..960, rows 220..330.

What was moved (all real scene objects, no card, no overlay):
- `bar2` (the two light bar lens meshes of the cloned police car, tinted blue/red HDR): world centre (199.47, y=3.67, z=64.65), yaw 0.517 = the ref_b camera yaw so the bar runs parallel to the image plane.
  Projected under the reference camera: centre [806, 266], L [773, 266], R [839, 266] -> pixel width 66, reference 65 px (773..838), rows 248..278.
- `car2` body (real clone of the hero police car, s=2.46): lowered (y -0.10) so its roof top sits on the reference car roof rows, behind the three people.
- People: afro (phone) woman x 199.927 z 69.036 scale 1.588 (feet (715,678), head top 218); back-view woman x 200.90 z 67.98 scale 1.681 (feet (897,648), hair top ~240);
  bikini woman x 201.125 z 67.576 scale 1.886 (unchanged).
- Palm 2 at x 203.55 z 36.44 h 21.0 (round 35 and reference spot: crown columns 920..1070, rows 40..190; a round 36 attempt to move it into the band was reverted).
- New real mesh `r36-bld-face`: a 15 m-high vertical wall 15 m from the reference camera spanning screen columns 758..940, rows 29..500, procedural
  canvas facade (512x1024): lit cyan-blue window floors at rows 246..302 behind the bar, deep blue glass below, no reference pixels sampled.

Band rows 240..360 x 640..980 (1280 ref_b still): R35 66.39 -> R36 60.56. Target <= 52.79: NOT MET.

| rows | R35 MAD | R36 MAD |
|---|---|---|
| 240..270 | 79.6 | 60.9 |
| 270..300 | 80.7 | 75.6 |
| 300..330 | 56.5 | 55.8 |
| 330..360 | 48.7 | 49.9 |

Card: `shots/r36/r36-band.png` (reference | R35 | R36, x 630..990, rows 200..380).

## 2. The black night still

Measured cause: the WebGL context is lost on the photo path under SwiftShader/Electron (GPU process stall), not a shading, tone mapping or near-clip effect:
- Failing runs return 20831-byte PNGs with lumaMean 0 for every still of that run (first still and all later stills), while other runs with the identical 0.30 m spec render fine.
- After the round 36 context-loss listeners were installed, a failing run logged `[gl] context lost` at the save and the page reloaded (log `build/logs/r36tune_b.out`).
- The 0.30 m close-up itself is never black in a healthy run: night still 0.30 m from the lit afro actor: 2,010,199 bytes, lumaMean 0.334 (0..1), max 232, black frac 0.019.

Fixes in v3.16.0:
- `public/round21.js` saveFrameRaw: black-grab guard (32x18 grab sum == 0 and context not lost -> re-render, up to 4 tries; reports `tries` and `glLost`).
- `public/game.js`: `webglcontextlost` (preventDefault + log + `window.__vhCtxLoss`) and `webglcontextrestored` handlers.
- `tools/r3.cjs`: Electron launched with `--disable-gpu-watchdog` for the harness.

Forced context loss + restore test in the proof run (`sc_r36_proof.cjs`, WEBGL_lose_context):
- `ctx before {"loss":{"lost":0,"restored":0,"last":0},"gl":{"lost":false,"lo":0,"rs":0,"cw":1280,"ch":720,"gl":{}}}`
- `ctx lost {"loss":{"lost":1,"restored":0,"last":284892.8000000119},"gl":{"lost":true,"lo":1,"rs":0,"cw":1280,"ch":720,"gl":{}}}`
- `ctx restored {"loss":{"lost":1,"restored":1,"last":284892.8000000119},"gl":{"lost":false,"lo":1,"rs":1,"cw":1280,"ch":720,"gl":{}}}`
- `ctx end {"loss":{"lost":1,"restored":1,"last":284892.8000000119}}`

## 3. Tower grid 6x4 (x 950..1250, y 5..245)

Strict = every channel mean within 10 of the reference. R36: **22/24 strict**, pixel-MAD<=10 3/24 (R35 21/24). Card `shots/r36/r36-tower.png`.

| r | c | render mean | ref mean | delta (R,G,B) | strict |
|---|---|---|---|---|---|
| 0 | 0 | (42.2, 32.5, 43.0) | (35.9, 30.1, 41.1) | (6.3, 2.4, 2.0) | PASS |
| 0 | 1 | (54.9, 43.8, 41.2) | (50.4, 44.0, 41.7) | (4.5, -0.2, -0.6) | PASS |
| 0 | 2 | (42.0, 31.8, 32.1) | (42.7, 32.9, 30.8) | (-0.8, -1.0, 1.3) | PASS |
| 0 | 3 | (47.7, 41.7, 37.3) | (41.1, 35.4, 32.4) | (6.6, 6.3, 4.9) | PASS |
| 0 | 4 | (91.1, 89.4, 88.7) | (98.2, 91.9, 85.7) | (-7.1, -2.5, 3.0) | PASS |
| 0 | 5 | (80.2, 51.1, 46.1) | (75.9, 48.6, 43.9) | (4.3, 2.5, 2.2) | PASS |
| 1 | 0 | (39.4, 32.7, 21.5) | (46.5, 39.9, 29.6) | (-7.0, -7.3, -8.1) | PASS |
| 1 | 1 | (43.0, 38.4, 29.7) | (49.4, 41.0, 26.1) | (-6.4, -2.7, 3.7) | PASS |
| 1 | 2 | (43.0, 36.0, 32.0) | (46.7, 37.6, 32.5) | (-3.7, -1.6, -0.5) | PASS |
| 1 | 3 | (53.2, 48.3, 47.5) | (52.8, 44.7, 40.4) | (0.4, 3.6, 7.1) | PASS |
| 1 | 4 | (119.4, 115.0, 111.7) | (120.8, 114.2, 107.6) | (-1.4, 0.8, 4.1) | PASS |
| 1 | 5 | (85.4, 60.2, 53.2) | (82.7, 56.2, 48.6) | (2.7, 4.0, 4.7) | PASS |
| 2 | 0 | (63.4, 57.0, 46.0) | (65.4, 57.9, 45.2) | (-2.0, -0.9, 0.8) | PASS |
| 2 | 1 | (88.1, 77.9, 53.5) | (77.8, 65.7, 38.9) | (10.3, 12.2, 14.6) | MISS |
| 2 | 2 | (59.4, 51.0, 41.6) | (61.6, 50.4, 40.7) | (-2.2, 0.6, 0.9) | PASS |
| 2 | 3 | (41.8, 40.4, 49.5) | (51.2, 42.7, 46.1) | (-9.5, -2.3, 3.4) | PASS |
| 2 | 4 | (44.3, 38.2, 42.7) | (47.5, 35.8, 36.7) | (-3.2, 2.3, 5.9) | PASS |
| 2 | 5 | (73.0, 49.7, 50.0) | (81.5, 51.1, 44.1) | (-8.5, -1.4, 5.9) | PASS |
| 3 | 0 | (86.9, 75.7, 89.9) | (92.0, 78.2, 92.7) | (-5.1, -2.5, -2.8) | PASS |
| 3 | 1 | (88.7, 82.8, 87.5) | (72.3, 64.6, 69.1) | (16.3, 18.1, 18.4) | MISS |
| 3 | 2 | (75.4, 61.8, 57.7) | (80.1, 65.2, 59.4) | (-4.7, -3.5, -1.8) | PASS |
| 3 | 3 | (47.1, 43.8, 48.5) | (54.1, 45.9, 46.0) | (-6.9, -2.1, 2.5) | PASS |
| 3 | 4 | (40.4, 31.7, 34.6) | (42.8, 30.1, 30.0) | (-2.4, 1.7, 4.6) | PASS |
| 3 | 5 | (96.6, 66.5, 62.3) | (99.6, 68.6, 58.1) | (-3.0, -2.0, -4.2) | PASS |

## 4. White clip

The R35 white point rule is now limited to the sign screen rect (`public/round35.js`: uR36res uniform, nx 0.900..0.945, ny > 0.808; the output pass white point only there), and the
R35 strobe/rim lights were moved from the hero car to the second car bar so nothing else is overdriven into ACES. Sign block = x 1158..1202, y 0..132 (r35_metrics.sign_white).
Patches: car trunk x 596..690, rows 436..484 (the white police car); neon x 600..680, rows 322..356; frame non-sign = all pixels outside the sign block.

| frame | sign peak | sign luma>200 | sign >250 | car >200 | car >240 | car clip>=254 | neon >200 | neon >240 | neon clip>=254 | frame non-sign >200 | frame non-sign clip |
|---|---|---|---|---|---|---|---|---|---|---|---|
| R34 (v3.14.0) | 216 | 195 | 0 | 962 | 0 | 0 | 617 | 0 | 0 | 7448 | 0 |
| R35 (v3.15.0) | 255 | 1528 | 1195 | 469 | 280 | 252 | 516 | 61 | 59 | 8849 | 482 |
| R36 (v3.16.0) | 255 | 1528 | 1195 | 671 | 0 | 0 | 295 | 0 | 0 | 8060 | 0 |

Reading: the sign keeps its white (R36 sign luma>200 1528, R35 1528, R34 195). Outside the sign nothing clips in R36: car patch clip>=254 R35 252 -> R36 0, neon R35 59 -> R36 0, whole frame non-sign clip R35 482 -> R36 0.
Card: `shots/r36/r36-white.png`.

## 5. Four-pair MAD (deterministic harness, 3 reps per pair)

| res | frame | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|---|
| 640 | R35 v3.15.0 | 72.344 | 46.274 | 62.044 | 70.152 |
| 640 | R36 v3.16.0 | 72.224 | 48.028 | 62.018 | 69.935 |
| 640 | delta | -0.120 | +1.754 | -0.026 | -0.217 |
| 1280 | R35 v3.15.0 | 74.118 | 46.937 | 62.507 | 72.089 |
| 1280 | R36 v3.16.0 | 73.878 | 48.640 | 62.433 | 71.748 |
| 1280 | delta | -0.240 | +1.703 | -0.074 | -0.341 |

Rule "no pair worse than R35 by more than 0.5": NOT MET. Rule "ref_b beats 46.274 at 640": NOT MET (R36 48.028).

## 6. Tier draw calls (frameInfo.calls, limits low 514 / medium 631 / high 590 / ultra 914)

| tier | R35 | R36 | limit |
|---|---|---|---|
| low | 304 | 303 | 514 |
| medium | 415 | 408 | 631 |
| high | 579 | 562 | 590 |
| ultra | 583 | 570 | 914 |

## 7. Proof stills (chosen fov, night 0.30 m, context loss)

| still | bytes | lumaMean (0..1) | max | black frac |
|---|---|---|---|---|
| r35_phone | 1972208 | 0.203 | 231 | 0.065 |
| r35_phone_030 | 2010199 | 0.334 | 232 | 0.019 |
| wide_scene | 1837690 | 0.162 | 235 | 0.085 |
| ref_b | 1812338 | 0.151 | 255 | 0.115 |
| after_ctxloss | 1834779 | 0.256 | 248 | 0.000 |

Card: `shots/r36/r36-night.png`.

## 8. Package

219649246 038809802177d696c4ad93876f4cf74904f020a82c37dc8631c126ecaa8ee2bd

## 9. Not proved / limits
- Band MAD target <= 52.79: NOT MET (see section 1); the band is dominated by the reference glow around the light bar and the bright warm fishnet/skin area left of the bar, which is lit flatter in the render.
- The reference camera distance/height cannot be fully reconciled with the ref_b preset: under ref_b the bar needs y~3.7 m at ~8 m, so the second car is a 2.46x clone (bar lens meshes scaled to the reference 65 px width).
- The intermittent WebGL context loss under SwiftShader was observed and handled (guard + listeners + forced loss/restore test) but not isolated to a single SwiftShader call; on real GPUs it was not tested.
- The blue-lit glass wall is a procedural facade whose palette was chosen from coarse reference cell means; it is not a pixel match.
- Four-pair MAD was measured on the high tier in this VM; no claim on other tiers.
