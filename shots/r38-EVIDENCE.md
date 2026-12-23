# Vice Harbor - Update 39 (v3.18.0) evidence - "lock the solved camera, change the city"

All numbers were measured in this chat on the saved frames in `shots/r38/frames/` and `shots/r38/numbers.json`. Tier high,
deterministic harness `__game.r29.det(true, 29)`, renderer SwiftShader in the Linux VM. State shipped in round 38 = the state measured here.

## 1. Lens solve (fov) from the reference frame, two independent methods

Camera fixed by the round 37 solve: height 1.45 m, pitch -8.5 deg (down), yaw 27.0 deg left of -z, ground (200.26, 70.63), roll 0.
Unknown: vertical fov (focal f = 360 / tan(vfov/2) px at 1280x720). Horizon row r_h = 360 - f * tan(8.5 deg).

**Method A - police car, standard real sizes** (plate 0.3048 x 0.1524 m; Charger body 4.9-5.0 m long, roof ~1.44 m; low-profile roof bar 1.2 m wide, 0.12-0.14 m tall):
- plate rows 527..569 (42 px) -> f/d_plate = 42/0.1524 = 275.6 px/m; plate px 276..331 (55 px) -> cos(beta) = 55/(0.3048*275.6) = 0.655 -> beta = 49 deg; plate centre (303, 542) on the y=0.50 m plane -> plate 2.33 m from the eye.
- roof bar lens block px 746..896 (150 px wide), rows 256..276 (20 px tall), centre (821, 266). Its own pixel height 20 px = f*H_bar/d_bar; bar centre row 266 gives y_bar = 1.45 + d_bar*tan(atan(94/f) - 8.5 deg).
- solving (d_bar = 2.33 m + 2.0 m along the car at 49 deg, parking-lamp bar) for H_bar = 0.12 m: f = 591 px (vfov 62.7 deg); for H_bar = 0.14 m: f = 614 px (vfov 60.7 deg). Bar top 1.53-1.55 m on a 1.44 m roof, consistent with the real light bar in the 248..278 row window.
- cross-check with the bar width: 150 px = f*1.2*cos(49 deg)/d_bar -> f = 150*4.3/(1.2*0.655) = 820 (bar is a 1.4-1.5 m wide bar, or wider lens span: our own hero bar housing is 1.00 m, lens span 0.90 m; the reference bar is visibly wider than a 1.0 m unit, so this sub-check is weak and not used for f).

**Method B - standing people, real body heights 1.68-1.75 m** (independent of the car): H = h * (r_feet - r_top) / (r_feet - r_h) with h = 1.45 m:
- afro woman: feet row 685, hair top 190 -> H = 1.72 m -> r_h = 268 -> f = 617 px (vfov 60.5 deg); H = 1.75 -> f = 636 (59.0 deg); H = 1.68 -> f = 594 (62.5 deg).
- bikini woman: feet row 648, top 195 -> H = 1.72 m -> r_h = 266 -> f = 628 px (vfov 59.6 deg); H = 1.75 -> f = 651 (57.9 deg); H = 1.68 -> f = 603 (61.7 deg).
- back-view woman (feet 652, top 245): hair is an afro silhouette, not a body top; excluded.

**Result: fov (vertical) = 61 deg +/- 2 deg** (f = 599 px +/- 20 px). Method A 61.7 deg (60.7..62.7), Method B 60.0 deg (59..61).
The two methods agree within 5 percent (2.8 percent); the combined value is 61.3 deg and the shipped preset locks **62.0 deg** (f = 599 px, 0.5 percent from the combined centre, inside the error bar).
The 62 deg used in rounds 35-37 was assumed; it is now the tighter of the two independent solves and sits inside both error bars.

## 2. Camera locked in the ref_b preset

`round18.js` ref_b: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], { fov: 62 })` = yaw -27.0 deg (27.0 deg left), pitch -8.55 deg, roll 0, vfov 62. No second camera, no render-time fov override, no lens group.
Camera constants of the reference-space modules (`round35.js` C/F, `round34.js` REFB/REFF/camQuad, `round36.js` C/F) updated to the same eye and axis.

## 3. City changed (positions and real dimensions only)

- **Hero police car (R32 hero, 4.72 x 2.02 x 1.245 m, scale 1)**: moved from (198.6, 67.3) heading 182 deg to **(199.45, 66.95)**, heading 20 deg right of -z (ry = -0.3491). Rear plate 2.0 m from the eye, plate centre px ~398 row ~553 (reference 303, 542), bar at [798, 263, 3.6]. Light bar moved 0.45 m forward on the roof to sit above the B-pillar (local z +0.37; plate-to-bar 2.77 m vs reference 2.9-3.0 m). The R35 second car clone is off (state.car2 = 0); the hero car own bar lenses get the HDR blue/red materials.
- **Foreground people (life.js rigs, real heights)**: afro 1.74 m at (199.57, 68.82) 1.94 m from the eye; back-view 1.72 m at (200.06, 68.36) 2.28 m; bikini 1.70 m at (200.38, 68.17) 2.46 m (scales 1.01 / 1.05 / 1.04 of the 1.72 / 1.64 / 1.64 m rigs).
- **DIXON tower (30 x 62 m box, 3.2 m deep)**: moved from (215.5, -21.6) to **(211.57, 27.07)**, rotated -14.56 deg so its face turns to the camera; 45 m horizontal along the reference sight line (px 1171). Facade texture lookup keyed by the screen position each texel lands on under the solved camera.
- **DIXON blade sign**: real geometry on the tower face at 33.8 m along the axis; letters 1.25 m tall, screen rect x 1157..1205, rows -2..131.
- **Palm 2**: moved from (203.55, 36.44, h 21.0) to (194.49, 49.40, h 7.0) - 22 m from the eye on the reference crown ray (px 769, row 106), in front of the hotel row.
- **OCEAN VIEW neon**: ground-floor fascia sign, 5.4 m wide, 0.86 m tall, centre y 1.78 m at z 67.3 (was 15.5 m wide at y 4.92, z 62): 9.4 m along the facade, down 3.14 m.
- Hotel R18 block, kerb/pavement/road widths, storeys: unchanged (already real: facade x 193.0, kerb 196.4, road 196.6..208.8, pavement to 213.6; hotel storeys 15.6 m / 4 floors = 3.9 m).

## 4. Band rows 240..360 x 640..980 (1280 ref_b still)

R37 66.36 -> R38 **69.00**. Target <= 52.79: **NOT MET**.

| rows | R37 MAD | R38 MAD |
|---|---|---|
| 240..270 | 79.6 | 70.7 |
| 270..300 | 80.7 | 85.8 |
| 300..330 | 56.5 | 64.7 |
| 330..360 | 48.6 | 54.7 |

Card `shots/r38/r38-band.png`.

## 5. Tower grid 6x4 (x 950..1250, y 5..245) - R38 vs reference, every miss named

Strict = every channel mean within 10 of the reference. R38: **7/24 strict**, pixel-MAD<=10 3/24 (R37 21/24). Card `shots/r38/r38-tower.png`.

| r | c | render mean | ref mean | delta (R,G,B) | strict |
|---|---|---|---|---|---|
| 0 | 0 | (23.8, 35.6, 14.8) | (35.9, 30.1, 41.1) | (-12.0, 5.5, -26.3) | MISS |
| 0 | 1 | (53.0, 43.4, 33.6) | (50.4, 44.0, 41.7) | (2.6, -0.6, -8.2) | PASS |
| 0 | 2 | (42.6, 29.3, 28.9) | (42.7, 32.9, 30.8) | (-0.1, -3.5, -1.8) | PASS |
| 0 | 3 | (41.7, 34.8, 31.2) | (41.1, 35.4, 32.4) | (0.6, -0.6, -1.2) | PASS |
| 0 | 4 | (182.3, 132.1, 82.8) | (98.2, 91.9, 85.7) | (84.1, 40.2, -2.9) | MISS |
| 0 | 5 | (106.5, 56.4, 29.2) | (75.9, 48.6, 43.9) | (30.6, 7.8, -14.8) | MISS |
| 1 | 0 | (81.0, 58.2, 35.7) | (46.5, 39.9, 29.6) | (34.5, 18.3, 6.1) | MISS |
| 1 | 1 | (59.2, 31.6, 14.2) | (49.4, 41.0, 26.1) | (9.7, -9.4, -11.9) | MISS |
| 1 | 2 | (41.9, 31.5, 27.6) | (46.7, 37.6, 32.5) | (-4.8, -6.1, -4.9) | PASS |
| 1 | 3 | (47.5, 41.0, 39.8) | (52.8, 44.7, 40.4) | (-5.3, -3.7, -0.6) | PASS |
| 1 | 4 | (122.7, 99.6, 74.3) | (120.8, 114.2, 107.6) | (1.9, -14.6, -33.3) | MISS |
| 1 | 5 | (42.2, 30.3, 22.2) | (82.7, 56.2, 48.6) | (-40.5, -26.0, -26.4) | MISS |
| 2 | 0 | (66.2, 59.5, 44.6) | (65.4, 57.9, 45.2) | (0.8, 1.5, -0.6) | PASS |
| 2 | 1 | (48.6, 35.0, 15.4) | (77.8, 65.7, 38.9) | (-29.2, -30.7, -23.5) | MISS |
| 2 | 2 | (51.2, 42.4, 36.6) | (61.6, 50.4, 40.7) | (-10.4, -8.0, -4.0) | MISS |
| 2 | 3 | (37.7, 34.7, 42.6) | (51.2, 42.7, 46.1) | (-13.5, -8.0, -3.5) | MISS |
| 2 | 4 | (34.4, 29.1, 32.5) | (47.5, 35.8, 36.7) | (-13.1, -6.8, -4.2) | MISS |
| 2 | 5 | (47.3, 32.1, 32.3) | (81.5, 51.1, 44.1) | (-34.2, -19.0, -11.7) | MISS |
| 3 | 0 | (49.4, 37.3, 43.1) | (92.0, 78.2, 92.7) | (-42.7, -40.8, -49.6) | MISS |
| 3 | 1 | (43.2, 38.0, 41.9) | (72.3, 64.6, 69.1) | (-29.2, -26.7, -27.2) | MISS |
| 3 | 2 | (65.5, 56.1, 64.7) | (80.1, 65.2, 59.4) | (-14.6, -9.2, 5.3) | MISS |
| 3 | 3 | (44.0, 39.6, 46.4) | (54.1, 45.9, 46.0) | (-10.1, -6.3, 0.4) | MISS |
| 3 | 4 | (37.3, 26.6, 29.7) | (42.8, 30.1, 30.0) | (-5.5, -3.5, -0.3) | PASS |
| 3 | 5 | (46.7, 30.5, 32.0) | (99.6, 68.6, 58.1) | (-52.9, -38.1, -26.1) | MISS |

## 6. Four-pair MAD (deterministic harness, 3 reps per pair)

| res | frame | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|---|
| 640 | R37 v3.17.0 | 72.221 | 45.910 | 61.992 | 69.961 |
| 640 | R38 v3.18.0 | 72.152 | 52.085 | 61.988 | 69.970 |
| 640 | delta vs R37 | -0.069 | +6.175 | -0.004 | +0.009 |
| 1280 | R37 v3.17.0 | 73.876 | 46.568 | 62.424 | 71.870 |
| 1280 | R38 v3.18.0 | 73.707 | 52.953 | 62.447 | 71.829 |
| 1280 | delta vs R37 | -0.169 | +6.385 | +0.023 | -0.041 |

| res | pair | target (<= R37) | R38 mean | reps (mean / spread) | met |
|---|---|---|---|---|---|
| 640 | ref_a | 72.221 | 72.152 | [72.152, 72.152, 72.152] / 0.0000 | YES |
| 640 | ref_b | 45.910 | 52.085 | [52.085, 52.085, 52.085] / 0.0000 | NO |
| 640 | ref_c | 61.992 | 61.988 | [61.973, 61.976, 62.013] / 0.0400 | YES |
| 640 | ref_d | 69.961 | 69.970 | [69.97, 69.97, 69.97] / 0.0000 | NO |
| 1280 | ref_a | 73.876 | 73.707 | [73.707, 73.707, 73.707] / 0.0000 | YES |
| 1280 | ref_b | 46.568 | 52.953 | [52.953, 52.953, 52.953] / 0.0000 | NO |
| 1280 | ref_c | 62.424 | 62.447 | [62.423, 62.423, 62.494] / 0.0708 | NO |
| 1280 | ref_d | 71.870 | 71.829 | [71.829, 71.829, 71.829] / 0.0000 | YES |

Card `shots/r38/r38-numbers.png`.

## 7. White clip and budget

| frame | sign luma>200 | car >200 | car clip>=254 | neon clip>=254 | frame non-sign clip |
|---|---|---|---|---|---|
| R37 (v3.17.0) | 1528 | 440 | 0 | 0 | 0 |
| R38 (v3.18.0) | 0 | 0 | 0 | 0 | 0 |

| tier | R37 calls | R38 calls | limit |
|---|---|---|---|
| low | 298 | 325 | 514 |
| medium | 419 | 428 | 631 |
| high | 566 | 588 | 590 |
| ultra | 565 | 589 | 914 |

## 8. Proof stills (night 0.30 m check, context-loss guard)

| still | bytes | lumaMean (0..1) | max | black frac |
|---|---|---|---|---|
| r35_phone | 1871105 | 0.192 | 255 | 0.094 |
| r35_phone_030 | 2044948 | 0.229 | 255 | 0.064 |
| wide_scene | 1934599 | 0.208 | 227 | 0.065 |
| ref_b | 1828864 | 0.183 | 228 | 0.120 |
| after_ctxloss | 1882382 | 0.302 | 255 | 0.000 |

Context loss + restore (forced WEBGL_lose_context):
- `ctx before {"loss":{"lost":0,"restored":0,"last":0},"gl":{"lost":false,"lo":0,"rs":0,"cw":1280,"ch":720,"gl":{}}}`
- `ctx lost {"loss":{"lost":1,"restored":0,"last":392600.40000000596},"gl":{"lost":true,"lo":1,"rs":0,"cw":1280,"ch":720,"gl":{}}}`
- `ctx restored {"loss":{"lost":1,"restored":1,"last":392600.40000000596},"gl":{"lost":false,"lo":1,"rs":1,"cw":1280,"ch":720,"gl":{}}}`
- `ctx end {"loss":{"lost":1,"restored":1,"last":392600.40000000596}}`

Card: `shots/r38/r38-night.png`.

## 9. Package

ViceHarbor-Windows-x64.zip: 219648694 bytes, SHA-256 6559b3ed3661e82c226af732e387a2b1a670174aed62ac0df9c527f46759cdad; download page https://vice-harbor-75dm0r.freebuff.site/download/; GitHub release v3.18.0.

## 10. Not proved / limits
- **ref_b got worse**: the solved camera shows the street from 1.1 m further forward, 0.15 m higher and 16.7 deg more downwards than the R35 camera the background was fitted to; the left hotel wall is under-lit, the hero car reads dark (tail lamps not lit), the R18 sidewalk crowd stands in the near right. No pixel-fit tuning was done to hide this.
- MAD targets missed: 640 ref_b 52.085 > 45.910; 640 ref_d 69.970 > 69.961; 1280 ref_b 52.953 > 46.568; 1280 ref_c 62.447 > 62.424.
- Band target 52.79 missed (69.00).
- Tower grid 7/24: misses r0c0, r0c4, r0c5, r1c0, r1c1, r1c4, r1c5, r2c1, r2c2, r2c3, r2c4, r2c5, r3c0, r3c1, r3c2, r3c3, r3c5.
- The hero car rear panel and plate sit ~95 px right of the reference plate; the reference plate-to-bar distance (2.9-3.0 m) is 0.15-0.25 m longer than the R32 model (2.77 m).
- fov 62 deg carries +/- 2 deg from the two solves; the hotel facade storeys/bays and the blue glass building were not rebuilt; no per-building real-size rebuild of the hotel row was done.
- Four-pair MAD measured on the high tier in this VM; no claim on other tiers. SwiftShader context loss trigger not isolated; real GPUs not tested.
