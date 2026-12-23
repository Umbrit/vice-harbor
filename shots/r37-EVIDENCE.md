# Vice Harbor - Update 38 (v3.17.0) evidence - "solve the camera"

All numbers were measured in this chat on the saved frames in `shots/r37/frames/` and `shots/r37/numbers.json`. Tier high,
deterministic harness `__game.r29.det(true, 29)`, renderer SwiftShader in the Linux VM. State shipped in round 37 = the state measured here.

## 1. Reference camera solve (ref_06.jpg, 1280x720)

Measured on the reference frame:
- People: afro woman feet row 685, hair top row 190 (495 px); back-view woman feet 652, hair top 245 (407 px); bikini woman feet 648, top 195 (453 px).
- Car: rear panel x 225..560 (335 px wide), rows 368..598 (230 px deck-to-bumper); tail lamps rows 370..425; rear wheel arch x 690..790 rows 555..650; front door 911 at x 1020..1050 rows 440..490.
- Light bar lens block x 771..838, rows 259..278 (centre (807, 267)); visible between the two hair silhouettes.
- Vertical convergence: DIXON tower right edge and the hotel verticals drift only ~2 deg from vertical over the visible height (tower column slope ~-0.055), so |pitch| is small by that measure and the focal length cannot be fixed from it (visible edges are too short and cropped).

Solved camera (used for the test in section 2):

| quantity | value | how |
|---|---|---|
| vertical fov | 62 deg (assumed) | tower/hotel vertical convergence too weak; kept from the preset |
| height above road | 1.45 m | horizon row and people heights (H = px * h / (feet_row - horizon_row)) |
| pitch | -8.5 deg (down) | horizon row ~270: atan((360-270)/599) |
| roll | 0 deg | sign column drift ~0 |
| ground position | (200.26, 70.63) | 1.9 m behind the car rear panel at beta ~59 deg from the car axis, yaw 27.0 deg to the bar |
| yaw | 27.0 deg | rear panel aspect + kerb vanishing direction (yaw 27..30 deg) |
| horizon row | ~270 | bar/deck rows + camera height |

Cross-checks:
- Distance to the car from the bar pixel height (1.49 m-group, rows 248..278, centre 1.62 m): 3.65 m to the bar = 1.9 m to the rear panel + 2.28 m along the car at cos(beta) 0.52. Agrees within 10 percent.
- Distance to the car from the rear panel (335 px wide, 230 px tall): 1.9 m at beta ~59 deg, consistent with the bar distance above.
- People heights at the depths that give those rows: afro 1.68 m (2.09 m), back 1.53 m (2.27 m), bikini 1.72 m (2.30 m).
- NOT measurable: the wheelbase. The rear wheel is hidden behind the people and the front wheel is out of frame, so the bar-height/wheelbase cross-check could not be run; the rear-panel cross-check above is the one trusted.

## 2. Putting that camera into the ref_b preset (tested, then reverted)

Test (tune scenario, 1280 still, R36 scene state): preset `ref_b: lookOpts([200.26, 1.45, 70.63], [195.72, -0.05, 61.72], {fov: 50})` = yaw 27.0 deg, pitch -8.55 deg.
- ref_b MAD at 1280: **50.66** with the scene of that moment (R36 preset camera: 48.64 at 1280); background-only 54.81 (old camera background-only with R35 foreground: 47.46... see build/logs/r37_s1.out).
- The hotel, OCEAN VIEW neon and DIXON tower leave their calibrated screen boxes because the street background was built for the R35 camera.

Decision: the ref_b preset stays at the round 35 camera: position (201.35, 1.30, 72.4) looking at (195.55, 3.0, 62.2) = yaw 29.6 deg, pitch +8.24 deg, fov 50 (renderer 62). Reason: the rule (ref_b < 46.274 at 640) and the background fitted to that camera; the solved camera cannot be shipped without re-fitting the whole street background, which this round did not do.

With the shipped preset the hero car roof bar is projected by `round35.measure()` to [654, 427, 5.76] (row, depth) - NOT rows 248..278. That is stated, not hidden.

## 3. Foreground rebuilt (R36 trick removed)

- Removed: `bar2` (the 0.874 x 0.371 m lens group at y 3.67), `car2` scale 2.46, the R36 actor scales 1.588 / 1.681 / 1.886, `hairK`, and the R36 wall `r36-bld-face` (default bld 0; the wall cost +0.5 MAD vs round 35 in ref_b).
- Kept from R36: the white point limited to the sign screen rect (`round35.js`), the context-loss guards.
- Foreground now: R32 hero police car (4.72 x 2.02 x 1.245 m; own roof bar housing 1.00 m, lens span 0.90 m, top 1.492 m), second real police car clone at scale 1, palm 2 at h 21.0 m, three life.js actors at the R35 scales 1.20 / 1.04 / 1.21 and the R35 positions.
- New in R37: the two red tail-light pools are damped inside the ref_b camera zone only - `round18.js` r18 parked-car pool 0.80 -> 0.08, `round32.js` hero-car pool 0.30 -> 0.06. Before: foreground road rows 600-720 ours (121,55,47) / (104,66,58) vs reference (30,16,16) / (33,19,19).

Band rows 240..360 x 640..980 (1280 ref_b still): R35 66.39 -> R37 66.36. Target <= 52.79: NOT MET.

| rows | R35 MAD | R37 MAD |
|---|---|---|
| 240..270 | 79.6 | 79.6 |
| 270..300 | 80.7 | 80.7 |
| 300..330 | 56.5 | 56.5 |
| 330..360 | 48.7 | 48.6 |

Card: `shots/r37/r37-band.png`.

## 4. Tower grid 6x4 (x 950..1250, y 5..245) - R37 vs reference, every delta

Strict = every channel mean within 10 of the reference. R37: **21/24 strict**, pixel-MAD<=10 3/24 (R35 21/24). Card `shots/r37/r37-tower.png`.

| r | c | render mean | ref mean | delta (R,G,B) | strict |
|---|---|---|---|---|---|
| 0 | 0 | (42.2, 32.5, 43.0) | (35.9, 30.1, 41.1) | (6.3, 2.4, 2.0) | PASS |
| 0 | 1 | (54.9, 43.9, 41.2) | (50.4, 44.0, 41.7) | (4.5, -0.2, -0.5) | PASS |
| 0 | 2 | (42.0, 31.9, 32.1) | (42.7, 32.9, 30.8) | (-0.8, -1.0, 1.3) | PASS |
| 0 | 3 | (47.7, 41.7, 37.3) | (41.1, 35.4, 32.4) | (6.6, 6.3, 4.9) | PASS |
| 0 | 4 | (91.1, 89.4, 88.7) | (98.2, 91.9, 85.7) | (-7.1, -2.5, 3.0) | PASS |
| 0 | 5 | (80.2, 51.1, 46.1) | (75.9, 48.6, 43.9) | (4.3, 2.5, 2.2) | PASS |
| 1 | 0 | (40.1, 33.3, 22.0) | (46.5, 39.9, 29.6) | (-6.4, -6.7, -7.6) | PASS |
| 1 | 1 | (41.4, 37.1, 29.6) | (49.4, 41.0, 26.1) | (-8.1, -3.9, 3.5) | PASS |
| 1 | 2 | (42.6, 35.7, 31.9) | (46.7, 37.6, 32.5) | (-4.1, -1.9, -0.6) | PASS |
| 1 | 3 | (53.2, 48.3, 47.5) | (52.8, 44.7, 40.4) | (0.4, 3.6, 7.1) | PASS |
| 1 | 4 | (119.4, 115.0, 111.7) | (120.8, 114.2, 107.6) | (-1.4, 0.8, 4.1) | PASS |
| 1 | 5 | (85.4, 60.2, 53.2) | (82.7, 56.2, 48.6) | (2.7, 4.0, 4.7) | PASS |
| 2 | 0 | (68.2, 61.9, 50.8) | (65.4, 57.9, 45.2) | (2.8, 4.0, 5.6) | PASS |
| 2 | 1 | (74.9, 67.0, 51.5) | (77.8, 65.7, 38.9) | (-3.0, 1.3, 12.6) | MISS |
| 2 | 2 | (55.8, 48.6, 42.8) | (61.6, 50.4, 40.7) | (-5.8, -1.8, 2.2) | PASS |
| 2 | 3 | (41.7, 40.4, 49.8) | (51.2, 42.7, 46.1) | (-9.6, -2.2, 3.7) | PASS |
| 2 | 4 | (44.3, 38.2, 42.7) | (47.5, 35.8, 36.7) | (-3.2, 2.3, 5.9) | PASS |
| 2 | 5 | (73.0, 49.7, 50.0) | (81.5, 51.1, 44.1) | (-8.5, -1.4, 5.9) | PASS |
| 3 | 0 | (87.8, 76.4, 93.1) | (92.0, 78.2, 92.7) | (-4.2, -1.8, 0.4) | PASS |
| 3 | 1 | (76.2, 72.5, 80.0) | (72.3, 64.6, 69.1) | (3.9, 7.9, 10.9) | MISS |
| 3 | 2 | (68.6, 61.1, 69.3) | (80.1, 65.2, 59.4) | (-11.5, -4.2, 9.9) | MISS |
| 3 | 3 | (46.5, 44.1, 50.7) | (54.1, 45.9, 46.0) | (-7.5, -1.8, 4.7) | PASS |
| 3 | 4 | (40.4, 31.7, 34.6) | (42.8, 30.1, 30.0) | (-2.4, 1.7, 4.6) | PASS |
| 3 | 5 | (96.6, 66.7, 62.4) | (99.6, 68.6, 58.1) | (-3.0, -1.9, 4.3) | PASS |

## 5. White clip (kept from R36)

The white point is limited to the sign screen rect (`public/round35.js`: uR36res uniform, nx 0.900..0.945, ny > 0.808). Sign block = x 1158..1202, y 0..132.
Patches: car trunk x 596..690, rows 436..484; neon x 600..680, rows 322..356; frame non-sign = all pixels outside the sign block.

| frame | sign peak | sign luma>200 | sign >250 | car >200 | car >240 | car clip>=254 | neon >200 | neon >240 | neon clip>=254 | frame non-sign >200 | frame non-sign clip |
|---|---|---|---|---|---|---|---|---|---|---|---|
| R34 (v3.14.0) | 216 | 195 | 0 | 962 | 0 | 0 | 617 | 0 | 0 | 7448 | 0 |
| R35 (v3.15.0) | 255 | 1528 | 1195 | 469 | 280 | 252 | 516 | 61 | 59 | 8849 | 482 |
| R37 (v3.17.0) | 255 | 1528 | 1195 | 440 | 0 | 0 | 516 | 0 | 0 | 8764 | 0 |

Card: `shots/r37/r37-white.png`.

## 6. Four-pair MAD (deterministic harness, 3 reps per pair)

| res | frame | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|---|
| 640 | R35 v3.15.0 | 72.344 | 46.274 | 62.044 | 70.152 |
| 640 | R37 v3.17.0 | 72.221 | 45.910 | 61.992 | 69.961 |
| 640 | delta vs R35 | -0.123 | -0.364 | -0.052 | -0.191 |
| 1280 | R35 v3.15.0 | 74.118 | 46.937 | 62.507 | 72.089 |
| 1280 | R37 v3.17.0 | 73.876 | 46.568 | 62.424 | 71.870 |
| 1280 | delta vs R35 | -0.242 | -0.369 | -0.083 | -0.219 |

Rule "no pair worse than R35 by more than 0.5": MET. Rule "ref_b below 46.274 at 640": MET (R37 45.91).
Card: `shots/r37/r37-numbers.png`.

## 7. Tier draw calls (frameInfo.calls, limits low 514 / medium 631 / high 590 / ultra 914)

| tier | R35 | R37 | limit |
|---|---|---|---|
| low | 304 | 298 | 514 |
| medium | 415 | 419 | 631 |
| high | 579 | 566 | 590 |
| ultra | 583 | 565 | 914 |

## 8. Proof stills (chosen fov, night 0.30 m, context loss)

| still | lumaMean (0..1) | max | black frac |
|---|---|---|---|
| r35_phone | 0.179 | 255 | 0.070 |
| r35_phone_030 | 0.267 | 255 | 0.052 |
| wide_scene | 0.197 | 241 | 0.096 |
| ref_b | 0.152 | 255 | 0.118 |
| after_ctxloss | 0.310 | 248 | 0.000 |

Card: `shots/r37/r37-night.png`. The five PNGs are in `shots/r37/r37proof_*.png` (1.9-2.0 MB each).

Context loss + restore (forced WEBGL_lose_context):
- `ctx before {"loss":{"lost":0,"restored":0,"last":0},"gl":{"lost":false,"lo":0,"rs":0,"cw":1280,"ch":720,"gl":{}}}`
- `ctx lost {"loss":{"lost":1,"restored":0,"last":283606.1999999881},"gl":{"lost":true,"lo":1,"rs":0,"cw":1280,"ch":720,"gl":{}}}`
- `ctx restored {"loss":{"lost":1,"restored":1,"last":283606.1999999881},"gl":{"lost":false,"lo":1,"rs":1,"cw":1280,"ch":720,"gl":{}}}`
- `ctx end {"loss":{"lost":1,"restored":1,"last":283606.1999999881}}`

## 9. Package

ViceHarbor-Windows-x64.zip, 219,648,052 bytes, SHA-256 0772afe0aab2a8aeaf7f54729d31ba8a5611ea4a870036db2f78e808425abfe1. v3.17.0 (APP_VERSION in the zip game.js).

## 10. Not proved / limits
- The solved camera is NOT in the ship preset. Under the R35 camera the real 1.49 m bar lands at rows ~427..434, not 248..278; the camera solve and the rule conflict because the street background is fitted to the +8.24 deg camera.
- Band target 52.79: see section 3 (honest number above).
- The three foreground people are still life.js rigs at scale 1.20 / 1.04 / 1.21, and the R18 parked police car still sits at (197.65, 66.5) behind the foreground; no true-scale rebuild of those people was possible under the R35 camera.
- The wheelbase cross-check could not be run (wheels hidden); fov 62 is assumed, not measured; roll 0 is from sign column drift only.
- The intermittent WebGL context loss under SwiftShader was handled (guard + listeners + forced loss/restore test) but not isolated to a single call; real GPUs were not tested.
- Four-pair MAD was measured on the high tier in this VM; no claim on other tiers.
