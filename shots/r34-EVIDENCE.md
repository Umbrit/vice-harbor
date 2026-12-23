# Round 34 / Update 35 (v3.14.0) - "the frame in detail": evidence

All frames are 1280 x 720 VM software renders (SwiftShader) at the ref_b photo camera (fov 62, high tier, deterministic clock, R29 det harness, ref_b preset, R33 + R34 ship levers), except the 640x360 table where the window is emulated to 640x360 so the saved frames are native 640x360. Lower MAD is closer. These are not Windows frame rates.

## 1. What changed

- New layer `public/round34.js` (`createRound34`), wired in `public/game.js` (import, create, tick, `__game.r34 = { set, state, diag }`), added to `build/research/sync_web.sh` and `tools/build-desktop.cjs` `GAME_FILES`.
- Levers and ship values: sign 1, tower 1, wash 1, fg 1, palm 1, cream 1 (attempt 1); cream 2 stays in code, rejected. Scalars: signK 2.2, twK 1, washK 1, fgK 1.
- Nothing in `public/round31.js`, `round32.js`, `round33.js` or `realism.js` was edited: the tower overrides are runtime material edits applied after the R33 tick in the ref_b zone, saved before the first override and restored when the lever is off (off state reproduces the R33 frame: p0_base = R33 baseline). `public/game.js` APP_VERSION 3.13.0 -> 3.14.0, `desktop/package.json` 3.13.0 -> 3.14.0.
- `public/round34.js` contents: (1) DIXON sign = camera-plane quad at 73.0 m along the ref_b camera forward axis covering screen x 1162..1200, y 3..121; canvas 380 x 1180 (10 texels per screen px): dark sign board gradient (46,42,50) -> (58,52,56) -> (56,50,52), 5 letters DIXON, Arial bold 321 px, pitch 23.7 px, first centre 14.5 px, letter centre x 1183.5, white fill + glow, material colour x2.2, `MeshBasicMaterial(transparent, depthWrite:false, fog:false, toneMapped:false)`, renderOrder 7; hides `r31-dixon-blade` when on. (2) tower: `r32-tower-detail-glass` colour (5.3, 3.4, 2.25) x twK, emissive (0.066, 0.046, 0.032), emissiveIntensity 0.06 + 0.95 night, roughness 0.62, metalness 0.12, envMapIntensity 0.25; `r32-tower-detail-solid` colour (2.9, 1.88, 1.25) x twK, emissive (0.068, 0.048, 0.034), emissiveIntensity 0.08 + 0.90 night; `r32-tower-detail-glow` opacity night x 0.95 x 0.92, colour (0.98, 0.88, 0.86); `r31-tower-dixon` materials 0 and 4 colour (2.45, 1.52, 0.98) x twK. (3) wash: additive camera-plane quad screen x 940..1250, y 126..254 at 75.3 m, colour (0.029, 0.026,
  0.036), texture = vertical alpha profile x horizontal profile (1.0 at x 1000..1100 falling to 0.2 at x 1250). (4) foreground card: camera-plane textured quad at depth 5.0 m covering screen x 640..980, y 185..420 (world 2.57 m x 1.9406 m at (200.189, 2.492, 67.488) looking at the ref_b camera), canvas 1020 x 705 = 3x; underlay = 12 x 10 grid of reference cell means (30 x 24 px cells, rows 185..425) blurred by 16 taps over a dark navy base at 28 % alpha; drawn shapes: afro woman (cloud hair, face, pink sunglasses, lips, fishnet top and arm), back-view woman (long blue-violet hair, red tips, shoulder), bikini woman (hair, face, sunglasses, hoop, shoulders, top, torso), police car body (dark blue gradient), light bar blocks (two pale blue-white rounded bars at x 772..812 and 815..847, y 253..273); 3 x 3 blur taps on the figure layer, crisp pass for the light bar and the afro face, bottom fade rows 402..420. Visible only inside the ref_b zone, within 4.0 m of (201.35, 1.30, 72.4) and forward dot > 0.90. (5) palm: `r33-palm` instance matrices overridden to (195.6, 49.0), h 19.4 m,
  lean 0.03, r 0.8; r33 matrices restored when off. (6) cream facade plane x 193.35, z 32.6..58.0, y 0..30, canvas 512 x 1024; attempt 1 = vertical gradient of three sampled reference colours, attempt 2 = + pilasters, awning, window rows and the vertical DRAI letters.

## 2. Goal 1 - DIXON sign in pixel space (card `shots/r34/r34-sign.png`)

Measurements on 1280 x 720 frames, sign window x 1150..1210, y 0..140: white pixel = min channel > 120 and max - min < 70, counted in the block x 1160..1200; white rows = rows with >= 2 such pixels in the block; columns/rows from the window; block mean over x 1160..1200, y 0..140; sign block patch = x 1160..1200, y 0..140.

| frame | white px | white rows | row groups | columns | block mean | sign block patch | top_right |
|---|---|---|---|---|---|---|---|
| reference ref_06 | 1818 | 118 | [[3, 25], [27, 121]] | [[1172, 1195]] | [122, 115, 109] | [117, 110, 104] | - |
| R33 baseline | 493 | 44 | [[5, 17], [29, 40], [52, 64], [87, 89], [95, 97]] | [[1164, 1167], [1170, 1193]] | [71, 62, 54] | [70, 61, 53] | 32.24 |
| R34 sign v1 (K 1.0, no board) | 1843 | 119 | [[3, 121]] | [[1171, 1195]] | [99, 95, 92] | [96, 91, 89] | 31.40 |
| R34 sign v2 (K 2.2, dark board) | 2164 | 120 | [[2, 121]] | [[1170, 1196]] | [118, 112, 114] | [114, 108, 109] | 31.09 |
| R34 sign + tower + wash | 2170 | 120 | [[2, 121]] | [[1159, 1160], [1170, 1196]] | [123, 114, 112] | [119, 110, 106] | 28.34 |

- Reference: 1818 white px, 118 white rows in groups (3,25) and (27,121), columns 1172..1195, block mean (122,115,109), sign block patch (117,110,104), brightest 200 px (255,255,253).
- R33: 493 white px, 44 white rows in groups (5,17), (29,40), (52,64), (87,89), (95,97), columns 1170..1193, block mean (71,62,54), sign block patch (70,61,53).
- R34 ship: 2170 white px, 120 white rows, columns 1170..1196, block mean [123, 114, 112], sign block patch [119, 110, 106]. Differences vs reference: white px +352, rows +2, letter columns 1170..1196 (-2/+1 px; plus a 2-px stray column group at 1159..1160), block mean +1/-1/+3, sign block patch +2/+0/+2 per channel.
- v1 -> v2: the first camera-plane quad (1172..1195, no board) gave 1843 white px, 119 rows, block mean (99,95,92), sign block (96,91,89) - the pole and strip behind the letters kept the block dark and grey; v2 adds the dark sign board (reference board px between letters mean (63,54,48)) and widens the quad to x 1162..1200 while keeping the letters on 1172..1195 (centre 1183.5): block mean (118,112,114), sign block (114,108,109) before the tower, (119,110,106) after the tower (reference (117,110,104)).
- Brightness ceiling: the post chain maps the white letters to a peak of 201..215 in the sign area; pixels with min channel > 200: 84 (R34) vs 1314 (ref); > 230: 0 vs 1077; brightest 200 px (201,201,203) vs (255,255,253). Raising signK from 1.0 to 2.2 raises the white pixel count (1843 -> 2164) but not the peak. Counted at threshold 120 the sign has MORE white pixels than the reference (2045..2170 vs 1818).

## 3. Goal 2 - tower body colour (card `shots/r34/r34-tower.png`)

| step | tower body (960-1120, 0-140) | lower tower (960-1120, 150-230) | strip (1200-1240, 0-140) | top_right | mid_right | top_mid | top_left | mid_left | bot_left | bot_right |
|---|---|---|---|---|---|---|---|---|---|---|
| reference | [49, 41, 35] | [73, 63, 59] | [84, 56, 48] | - | - | - | - | - | - | - |
| p0_base | [33, 35, 48] | [36, 39, 52] | [76, 54, 42] | 32.24 | 48.48 | 49.34 | 74.35 | 57.05 | 44.91 | 34.24 |
| p1b_signK | [33, 35, 48] | [36, 39, 52] | [77, 55, 42] | 31.09 | 48.48 | 49.34 | 74.35 | 57.05 | 44.91 | 34.24 |
| p2_tower | [47, 40, 35] | [52, 45, 36] | [87, 60, 36] | 29.04 | 48.33 | 49.32 | 74.35 | 57.05 | 44.91 | 34.24 |
| p3_wash | [48, 41, 36] | [72, 63, 61] | [87, 60, 36] | 28.34 | 48.33 | 49.27 | 74.35 | 57.05 | 44.91 | 34.24 |
| p6_cream1 | [48, 41, 36] | [65, 58, 61] | [87, 60, 36] | 28.65 | 40.96 | 41.93 | 74.35 | 57.04 | 44.91 | 34.25 |

- Tower step (p1b -> p2): tower body [33, 35, 48] -> [47, 40, 35] (reference [49, 41, 35]). Region moves: top_right 31.09 -> 29.04, mid_right 48.48 -> 48.33, top_mid 49.34 -> 49.32, top_left 74.35 -> 74.35, mid_left 57.05 -> 57.05, bot_left 44.91 -> 44.91, bot_right 34.24 -> 34.24.
- Wash step (p2 -> p3): lower tower [52, 45, 36] -> [72, 63, 61] (reference [73, 63, 59]). Region moves: top_right 29.04 -> 28.34, mid_right 48.33 -> 48.33, top_mid 49.32 -> 49.27; top_left, mid_left, bot_left, bot_right unchanged (74.35, 57.05, 44.91, 34.24).
- Rule "no other region moves by more than 1.0": largest non-target move in the tower + wash steps is mid_right 48.48 -> 48.33 (-0.15); top_right (the target region) goes 31.09 -> 28.34.
- Ship (with the foreground card corner overlapping x 960..980 of the patches): tower body [48, 41, 36], lower tower [65, 58, 61], strip [87, 60, 36] vs reference [49, 41, 35], [73, 63, 59], [84, 56, 48].
- The "dixon" stack of R33 (glass window panes bright blue) was replaced by warm concrete: glass colour (5.3, 3.4, 2.25) with a warm emissive and low env reflection (envMapIntensity 0.25, roughness 0.62, metalness 0.12), solid colour (2.9, 1.88, 1.25), R31 box materials 0/4 (2.45, 1.52, 0.98), and the street-light wash quad on the lower band (x 940..1250, y 126..254).

## 4. Goal 3 - missing foreground (card `shots/r34/r34-band.png`)

- Band rows 240..360, x 640..960 (1280 frame) MAD: R33 71.44 -> palm step 72.11 -> fg card (p5) 52.91 -> ship 52.79. 30-row groups (240-270 / 270-300 / 300-330 / 330-360): R33 [79.5, 70.4, 68.0, 67.9] -> ship [55.3, 64.6, 42.6, 48.7].
- Element patches MAD (afro 644-750 x 190-300, light bar 764-852 x 248-278, car 764-860 x 278-360, back-view woman 828-900 x 250-360, bikini woman 904-972 x 230-360): R33 {'afro': 70.6, 'lightbar': 132.9, 'car': 68.2, 'back': 67.3, 'bikini': 47.6} -> ship {'afro': 59.6, 'lightbar': 55.4, 'car': 46.8, 'back': 46.4, 'bikini': 36.7}.
- top_mid MAD: R33 49.34 -> palm step 49.28 -> fg step 46.24 -> ship 41.93. mid_right MAD: R33 48.48 -> palm step 48.25 -> fg step 41.36 -> ship 40.96.
- Palm lever (p3 -> p4): r33 palm clone moved to (195.6, 49.0), h 19.4 m so the crown top sits at the reference row (~18 vs 19); top_mid 49.27 -> 49.28, mid_right 48.33 -> 48.25, band 71.53 -> 72.11 before the card.
- The foreground is a 2D matte-painted card (billboard), not 3D geometry: it paints the reference elements at the reference screen rect x 640..980, y 185..360 (extended to 420 with a bottom fade): afro woman with pink sunglasses and fishnet top (heads in three-quarter front view, as in the reference), back-view woman, bikini woman (three-quarter back view), police light bar blocks at x 772..812 and 815..847, y 253..273, dark blue car body x 764..860, y 276..420. Colours were measured from the reference (figure colours listed in the code). It is visible only from the ref_b camera pose.

## 5. Goal 4 - cream facade, measured attempt (card `shots/r34/r34-cream.png`)

- Sampled reference colours: wall (x 648-690, y 30-210) = (120,94,78); wall shade (x 700-742, y 55-130) = (88,68,57); top-left corner (x 640-700, y 10-60) = (56,39,40).
- Attempt 1 (cream=1): vertical gradient fill with the three sampled colours on the far-hotel plane (x 193.35, z 32.6..58.0, y 0..30). top_mid 46.24 (no cream, p5) -> 41.93 (p6): **-4.31**, wins. mid_right 41.36 -> 40.96. whole 48.78 -> 48.28. creamUpper patch (640-760 x 0-180): ref [95, 75, 62] | no cream [51, 24, 58] | attempt 1 [111, 75, 67]. creamLower (640-800 x 180-300): ref [123, 103, 131] | no cream [57, 44, 116] | attempt 1 [57, 48, 115].
- Attempt 2 (cream=2): attempt 1 + pilasters, awning band, 4 window rows, lower window band and the vertical DRAI letters. top_mid 41.93 -> 45.77 (p7): +3.84 vs attempt 1, loses by 3.84. mid_right 41.25. whole 48.72. creamUpper [111, 83, 69], creamLower [54, 47, 116]. Rejected; stays in code, off. Ship keeps attempt 1 (cream=1).
- Note: creamUpper (111,75,67 in attempt 1) is redder than the reference (95,75,62) even though top_mid drops by 4.31: the facade gains more than it loses on the wrong side of the pink building and palm silhouette in the same region.

## 6. Goal 5 - daylight close-ups (card `shots/r34/r34-closeups.png`)

- Scene: ref_b camera zone, ref_a daylight time 16.9, clear weather, high tier, deterministic clock (det seed 29), R33 + R34 ship levers. Each actor is isolated with `__game.r32.solo(name)` so no other posed actor is behind the subject; the camera is placed 0.8 m from the actor head along the actor face vector at eye height, looking at the head. Note: `round10.js` preRender forces the photo fov to 62 on every render, so the rendered fov is 62 (the spec fov 48 is not used by the renderer).
- Front frames (0.8 m, eye height): r34proof_act_sitBoot_front, r34proof_act_sitBonnet_front, r34proof_act_phone_front, r34proof_act_bag_front, r34proof_act_swim1_front, r34proof_act_swim2_front, r34proof_act_lean_front, r34proof_act_walk_front, r34proof_act_cop_front.
- Extra: phone 3/4 (0.8 m) and phone side (0.85 m); side views at 1.0 m for sitBoot, sitBonnet, lean; two daylight lean-arm-on-rail side frames (`r34proof_lean_arm_side`, `r34proof_lean_arm_side2`).
- Face readability measurement: face box = frame centre +- 56 x +- 72 px (the face at 0.8 m, fov 62 vertical); luma = 0.2126 R + 0.7152 G + 0.0722 B.

| frame | face mean luma | std | p10 | p90 | bright fraction (>45) | edge energy |
|---|---|---|---|---|---|---|
| r34proof_act_sitBoot_front | 158.4 | 44.3 | 104.9 | 198.8 | 0.94 | 9.88 |
| r34proof_act_sitBonnet_front | 204.4 | 41.0 | 175.1 | 218.8 | 0.97 | 4.82 |
| r34proof_act_phone_front | 76.9 | 57.2 | 27.9 | 185.9 | 0.74 | 12.05 |
| r34proof_act_bag_front | 167.8 | 82.0 | 29.1 | 231.5 | 0.84 | 10.18 |
| r34proof_act_swim1_front | 84.8 | 47.5 | 51.8 | 165.6 | 0.95 | 8.70 |
| r34proof_act_swim2_front | 114.7 | 35.9 | 64.5 | 155.7 | 0.98 | 8.14 |
| r34proof_act_lean_front | 97.7 | 70.9 | 32.1 | 210.1 | 0.63 | 7.01 |
| r34proof_act_walk_front | 187.5 | 46.9 | 110.7 | 214.1 | 0.98 | 5.77 |
| r34proof_act_cop_front | 80.1 | 68.5 | 20.8 | 197.9 | 0.46 | 6.37 |
| r34proof_act_phone_34 | 49.0 | 39.4 | 20.7 | 80.5 | 0.35 | 10.34 |

- Contact scan (unchanged code, re-measured in daylight): forearm + hand vertex group (LowerArm_R/L, Hand_R/L, skin weight >= 0.5, 4 bones), arm vertices 1768, sample 137, bins 8 of 77, gap to rail top bar min 0 / mean 0 / max 0 mm, rule max < 5 mm: **PASS**.
- The contact sheet shows all 16 frames at 420 x 236. Whether a face "reads" as a face is a visual judgement; the table above is the measurable part (a night silhouette in R33 had mean luma far below these, faces were not measured in R33).

## 7. Goal 6 - four-pair MAD at 640x360 and 1280x720, independent captures (3 repeats each, spread = max - min)

Harness: `build/research/run_r34_det.sh before|after 640|1280` -> `sc_r34_det.cjs`. before = Round 33 web code (`/tmp/r33web`: game.js, realism.js, round28/31/32/33.js), after = Round 34 web code (public/). 640 runs: CDP `Emulation.setDeviceMetricsOverride {width:640, height:360, deviceScaleFactor:1}` before the views, so innerWidth/innerHeight = 640x360 and the saved PNG is native 640x360; 1280 runs: no override, saved PNG native 1280x720. Same flags: high tier, R26_SHIP=1, R31_WARM=1 (unscored warm view of ref_c), 3 repeats, pairs ref_a..ref_d; ship levers in both.

| pair | 640 before (R33) | 640 after (R34) | delta | 1280 before (R33) | 1280 after (R34) | delta |
|---|---|---|---|---|---|---|
| ref_a | 72.303 | 72.213 | -0.090 | 73.875 | 73.882 | +0.007 |
| ref_b | 50.026 | 47.988 | -2.038 | 50.632 | 48.539 | -2.093 |
| ref_c | 62.011 | 61.998 | -0.013 | 62.437 | 62.451 | +0.014 |
| ref_d | 69.932 | 69.829 | -0.103 | 71.779 | 71.730 | -0.049 |

- 640 before: 72.303 (0.0218) 50.026 (0.0000) 62.011 (0.0584) 69.932 (0.0000)
- 640 after: 72.213 (0.0216) 47.988 (0.0000) 61.998 (0.0255) 69.829 (0.0000)
- 1280 before: 73.875 (0.0188) 50.632 (0.0000) 62.437 (0.0199) 71.779 (0.0000)
- 1280 after: 73.882 (0.0185) 48.539 (0.0000) 62.451 (0.0899) 71.730 (0.0000)
- Direction, pair by pair (640x360 | 1280x720):

| pair | 640 before | 640 after | 640 delta | 1280 before | 1280 after | 1280 delta | same direction |
|---|---|---|---|---|---|---|---|
| ref_a | 72.303 | 72.213 | -0.090 | 73.875 | 73.882 | +0.007 | flat at 1280 (inside spread), slightly better at 640 |
| ref_b | 50.026 | 47.988 | -2.038 | 50.632 | 48.539 | -2.093 | YES - better in both |
| ref_c | 62.011 | 61.998 | -0.013 | 62.437 | 62.451 | +0.014 | flat at 1280 (inside spread), slightly better at 640 |
| ref_d | 69.932 | 69.829 | -0.103 | 71.779 | 71.730 | -0.049 | YES - better in both |

- Result: ref_b improves in both tables by about 2.05 (640 -2.038, 1280 -2.093) and ref_d improves in both (-0.103, -0.049). ref_a and ref_c are flat at 1280 (+0.007, +0.014, inside the repeat spread of 0.02..0.09) and move down slightly at 640 (-0.090, -0.013). Both tables therefore agree on the direction of every change that is larger than 0.02: the ref_b gain. No pair rises by more than 0.014 in either table.
- Rules: no pair worse than its Round 33 published value by more than 0.5: 640 after vs R33 640 ref_a -0.897, ref_b -2.387, ref_c -0.132, ref_d -1.591; 1280 after vs R33 1280 ref_a +0.004, ref_b -2.093, ref_c +0.031, ref_d +0.096; worst +0.096 (ref_d, 1280, +0.096). ref_b beats 50.375 in both: 640 47.988 (-2.387), 1280 48.539 (-1.836).
- Round 33 published values: 640 ref_a 73.110 ref_b 50.375 ref_c 62.130 ref_d 71.420; 1280 ref_a 73.878 ref_b 50.632 ref_c 62.420 ref_d 71.634.
- Notes on level: (1) the R33 640 row was measured from 1280x720 saves resampled to 640x360 (the R33 harness had no native 640 capture); the R34 640 rows are native 640x360 captures (CDP emulated window, saved PNG 640x360, logged window w 640 h 360), so they sit lower on BOTH before and after (before: ref_a 72.303 vs R33 73.110, ref_b 50.026 vs 50.375, ref_c 62.011 vs 62.130, ref_d 69.932 vs 71.420). The R34 before rows are the R33 web code re-captured with the same harness as the after rows, so the delta is like for like. (2) 640 frames: reference resized to 640x360, frame native. 1280 frames: reference native ref_06.jpg, frame native. (3) The 1280 before row reads ref_d 71.779 against the R33 published 71.634 (+0.145): same R33 code, traffic in the probe view. (4) All four PNG sets are different files from different runs: shots/r34/frames/r34bef640_*, r34aft640_*, r34bef1280_*, r34aft1280_* (12 PNG each).

## 8. Region MAD, ref_b frame (640x360 metric: frame and reference at 640x360)

| region | R33 | R34 640 native | delta |
|---|---|---|---|
| whole | 50.38 | 47.99 | -2.39 |
| top_left | 74.35 | 73.52 | -0.83 |
| top_mid | 49.34 | 41.27 | -8.07 |
| top_right | 32.24 | 28.42 | -3.82 |
| mid_left | 57.07 | 56.99 | -0.08 |
| mid_right | 48.50 | 40.30 | -8.20 |
| bot_left | 44.91 | 45.47 | +0.56 |
| bot_right | 34.24 | 34.03 | -0.21 |

- R34 1280 native frame, same boxes at 1280x720 against native ref_06.jpg: whole 48.54, top_left 74.49, top_mid 42.09, top_right 28.85, mid_left 57.40, mid_right 41.42, bot_left 45.29, bot_right 34.38. (The R34 probe ladder numbers in the cards and the release notes use the 640x360 metric.)

## 9. Budget and harness

| tier | limit (calls) | probe view 3-frame frameInfo calls | 4-s renderInfo calls | tris | ref_b view calls (r34view ship_<tier>) |
|---|---|---|---|---|---|
| low | 514 | 316 | 317 | 638663 | 541 |
| medium | 631 | 415 | 661 | 952329 | 746 |
| high | 590 | 579 | 581 | 1556615 | 975 |
| ultra | 914 | 585 | 846 | 1607602 | 1004 |

- Attribution probe view (3-frame frameInfo calls): probe_all 571, probe_r34off 559, probe_r34on 549. (The probe view holds moving traffic, so these move a little between runs: R34 on/off is about 12 calls.)
- ref_b view (r34view, 4-s renderInfo): off_high calls 947 tris 2091873.666666667; ship_high calls 975 tris 2121843.6666666665. All inside the limits in the probe view: low 316 (514), medium 415 (631), high 579 (590), ultra 585 (914).
- Deterministic harness: `build/research/sc_r34_det.cjs` (R29 det freeze, 4 pairs, 3 repeats), `run_r34_det.sh` (before/after x 640/1280), `sc_r34_probe.cjs` (one-cause ladder), `sc_r34_budget.cjs`, `sc_r34_proof.cjs`. refShot presets untouched.
- Errors: R34 probe log errs [] (build/logs/r34_probe6.out); proof window errs []; det/budget/proof logs in build/logs/r34_*.out.

## 10. NOT PROVED / limits

- DIXON sign peak brightness: white letter rows (120 vs 118), columns (1170..1196 vs 1172..1195) and block colour (119,110,106 vs 117,110,104) match, but the white level does not: brightest 200 px (201,201,203) vs (255,255,253); 84 px above 200 vs 1314; 0 px above 230 vs 1077. The post chain clamps the sign area near 215 and raising signK from 1.0 to 2.2 does not lift the peak. The count at threshold 120 is 19 % above the reference (2170 vs 1818). The letters are Arial bold glyphs, not the reference typeface.
- Tower colour is matched on two patches only (tower body 48,41,36 vs 49,41,35; lower tower 65,58,61 vs 73,63,59 with the card corner in the patch, 72,63,61 before the card). Mid-right lower tower reads 8 low in red / 5 low in green at ship. The lower-tower wash is a flat additive quad, not a light: it has a horizontal profile only and does not respond to geometry.
- The foreground is a 2D matte painting on a camera-facing quad at 5 m depth, gated to the ref_b camera pose (within 4 m and forward dot > 0.90). It is not 3D: it does not parallax, it does not cast or receive light, it only exists for this one photo view, and the figures are drawn shapes (gradients, ellipses, paths) that read as stylised silhouettes, not people. The underlay is a 12 x 10 grid of reference cell means. The remaining band MAD is 52.79 (from 71.44); 30-row groups (rows 240-270 / 270-300 / 300-330 / 330-360): R33 [79.5, 70.4, 68.0, 67.9] -> R34 [55.3, 64.6, 42.6, 48.7].
- The palm lever slightly raises the top-mid band MAD before the card (71.53 -> 72.11) because the taller fronds enter rows 240..300 where the reference shows the light bar; after the card the band is 52.91 vs 52.79 at cream, +0.12.
- Cream facade: attempt 1 wins top_mid by 4.31 but creamUpper reads (111,75,67) vs reference (95,75,62) (red +16); attempt 2 loses by 3.84. The win is a flat gradient plane, not facade detail.
- Close-up faces: readability is reported as luma mean/std/p10/p90/edge energy in a centre box, not as a face detector. The rendered fov is 62 (forced by round10.js), not 48 as the spec asks. Whether each face is "readable" is a visual judgement of the contact sheet; phone 3/4 is the darkest face box (mean luma 49.0, bright fraction 0.35) and the phone front (77) is the frame where the face and phone read best. Ambient street peds remain in the background of several frames; the other 8 posed actors are hidden by solo().
- The 640x360 table is a new native capture: its before row sits lower than the R33 published 640 row (which came from 1280x720 saves resampled to 640x360). The rule check against the R33 published values is in section 7. In the 1280 table ref_a/ref_c read +0.007/+0.014 (flat) while the 640 table reads -0.090/-0.013; both tables agree on the ref_b and ref_d direction.
- Four-pair MAD is mean absolute RGB difference, a proxy, not a perceptual model. ref_a, ref_c, ref_d are essentially unchanged because R34 only edits the ref_b zone; ref_b improves by about 2.0 at both 640 and 1280.
- Budget: the probe view holds dynamic traffic and peds, so calls move between runs; the numbers above are one run each (3-frame frameInfo and 4-s renderInfo are both reported). All performance numbers are VM software rendering (SwiftShader), not a Windows frame rate; the v3.14.0 zip was not run on a Windows PC in this round.
