# Vice Harbor Round 43 (Update 44, v3.23.0) - merged road light, real kerb lamp, glyph tone path, real tower face, plate, band look-first

Camera: LOCKED, unchanged. ref_b preset `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, no scaled clone, no 2D card, no screen-locked texture, no render-time fov override, no per-region lookup table. Full proof with spreads, rows and crops: shots/r43/EVIDENCE.md, shots/r43/numbers.json, shots/r43/crops/.

## Eight-pair MAD (deterministic harness, 3 reps, spread in numbers.json)

| res | pair | R43 | spread | R42 | target | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_a | 71.826 | 0.0000 | 71.807 | 71.800 | MISSED |
| 640 | ref_b | 41.129 | 0.0134 | 41.362 | 40.500 | MISSED |
| 640 | ref_c | 61.977 | 0.0355 | 61.983 | 61.963 | MISSED |
| 640 | ref_d | 70.257 | 0.0000 | 70.167 | 69.954 | MISSED |
| 1280 | ref_a | 73.422 | 0.0000 | 73.394 | 73.390 | MISSED |
| 1280 | ref_b | 41.906 | 0.0040 | 42.248 | 42.000 | MET |
| 1280 | ref_c | 62.408 | 0.0243 | 62.413 | 62.396 | MISSED |
| 1280 | ref_d | 72.117 | 0.0000 | 72.029 | 71.829 | MISSED |

## Band rows 240-360 x 640-980 (1280 ref_b still)
- R43 **65.87**, R42 65.75, target 52.79: MISSED. Rows: 240..270 65.1 (R42 64.8), 270..300 80.4 (R42 80.4), 300..330 65.6 (R42 65.5), 330..360 52.4 (R42 52.3).
- Look-first finding: reference rows 270-300 are the fishnet woman pink-lit chest/top (ref (192,130,143) against our (79,55,34)), the police cruiser rear glowing blue under its light bar (ref B 136-190 against our 13-31), the blue-lit long-haired woman and the right woman purple top. Our frame has the dark road and the R35 foreground figures there; this needs a rebuild of the band content (blue cruiser light, crowd pose), not a light tweak. Band not changed this round.

## Tower grid 6x4 and tower region
- Strict grid: **5/24** (R42 7/24). Covered-excluded: **1/9** kept cells pass (excluded as covered by palm crowns/trunks, the blade sign box, crowd heads/hands, blue building edge: r0c0, r0c4, r1c0, r1c4, r2c0, r2c1, r2c3, r2c4, r2c5, r3c0, r3c1, r3c2, r3c3, r3c4, r3c5).
- Tower region 950-1280 x 0-360: ref 64,50,53, R42 46,39,36 (MAD 36.8), R43 57,47,42 (MAD 35.8).

## DIXON sign glyphs (own tone path)
- Sign rect (1150-1206 x 0-136) luma>200: **1368 px** (target 1300-1500), R42 343 px; peak 240; frame pixels >=254: **0** (target 0); frame non-sign >200: 15036 (R42 15043).
- Rule: `public/round9.js` (r9-grade, display-referred) inside the blade rect (vUv.x 0.900-0.9415, vUv.y > 0.811): a bright neutral pixel is moved to glyph tone 0.9412 (240) with smoothstep(0.50, 0.66); the rect ends before the non-sign mask edge. Glyph material colour 1.30 (unlit).

## Region table (1280 ref_b still; reference | R43 | R42; MAD R43 / R42)

| region | reference | R43 | MAD | R42 | MAD | verdict |
|---|---|---|---|---|---|---|
| hotel wall upper | 131,50,70 | 123,52,64 | 57.1 | 123,52,64 | 57.1 | at or below R42 |
| hotel wall mid | 146,65,99 | 168,62,94 | 59.5 | 168,62,94 | 59.5 | at or below R42 |
| OCEAN VIEW sign | 201,98,130 | 212,114,151 | 61.6 | 212,114,151 | 61.6 | at or below R42 |
| centre building 480-640 | 75,45,53 | 76,23,39 | 35.2 | 76,23,39 | 35.2 | at or below R42 |
| DAD building 600-700 | 80,58,48 | 63,41,24 | 38.2 | 63,41,24 | 38.2 | at or below R42 |
| palm 700-840 | 91,77,62 | 50,41,25 | 52.1 | 49,41,25 | 52.0 | WORSE than R42 |
| blue-glass 760-940 | 67,60,68 | 46,48,40 | 43.2 | 46,49,43 | 42.9 | WORSE than R42 |
| blue rows246-302 | 105,96,146 | 76,55,66 | 72.5 | 76,56,68 | 72.3 | WORSE than R42 |
| DIXON tower 950-1280 | 64,50,53 | 57,47,42 | 35.8 | 46,39,36 | 36.8 | at or below R42 |
| DIXON sign 1157-1205 | 109,102,96 | 110,103,97 | 39.2 | 95,91,84 | 40.1 | at or below R42 |
| hero car 230-560 | 71,36,39 | 71,42,40 | 40.7 | 70,41,40 | 40.7 | at or below R42 |
| car red lamp 400-560,370-430 | 168,108,99 | 169,106,90 | 84.2 | 169,106,90 | 84.2 | at or below R42 |
| plate 276-331,527-569 | 167,136,130 | 137,131,126 | 91.0 | 133,129,124 | 90.6 | WORSE than R42 |
| road bottom-left | 51,28,29 | 49,28,28 | 24.9 | 24,19,21 | 25.3 | at or below R42 |
| road bottom-mid | 26,15,14 | 32,20,22 | 19.2 | 32,20,22 | 19.2 | at or below R42 |
| road bottom-right | 27,20,18 | 20,11,24 | 13.6 | 21,20,23 | 13.4 | WORSE than R42 |
| near right 960-1280,360-720 | 50,31,29 | 21,13,26 | 28.9 | 21,18,26 | 28.9 | at or below R42 |

## Steps (Amrit order)
1. **Hidden light restored** (`public/round18.js`): all R18 ground pools merged into one additive mesh `r43-pool-merged`, all road streaks into `r43-streak-merged` (original texture, UVs, vertex colour); the R42 trim block is removed; pools 0.25, streaks 0.5 in the ref_b zone. Bottom-left 49,28,28 (R42 24,19,21) MAD 24.9 (R42 25.3); bottom-mid MAD 19.2 (R42 19.2); bottom-right 20,11,24 MAD 13.6 (R42 13.4).
2. **Real kerb lamp** (`public/round39.js`): `r43-kerb-spot` SpotLight, colour 1.45/1.00/0.50, intensity 12.5, cone 0.42 rad, penumbra 0.60, range 7.0 m, decay 1.8, at (197.15, 3.4, 70.66) aimed at (197.55, 0.0, 69.90).
3. **Sign glyphs**: see above; crops `shots/r43/crops/r43-sign.png`, `r43-ocean.png`.
4. **Tower face real geometry** (`public/round35.js`, `round31.js`, `round32.js`): root cause - the R31 DIXON box had never been added to its group (`gTowers.add(dix)` sat after a `//` comment since Round 41), so box, R32 facade and R35 face never reached the scene. Add restored; box moved back to (212.81, 31, 22.28) so the face sits 0.35 m behind the blade; new face `r43-tower-face` (18 bays x 20 floors: piers, spandrels, sills, mullions, transoms, recessed glass, lit panes, warm balconies bays 8+), real stone backing material and real key SpotLight `r43-tower-key` (intensity 280, colour 1.00/0.80/0.68, at (204.0, 12.0, 42.0) aimed at (209.6, 9.0, 24.6), cone 0.95, penumbra 1.0, range 80, decay 1.4).
5. **Plate** (`round32.js`, `round9.js`): real quad and digits kept (paint 1.62/1.14/1.13). A plate tone lift was built and measured (box mean (148,136,132), MAD 96.4; core-only (143,133,125), MAD 93.1) and reverted under the no-region-worse rule; plate 137,131,126 (ref 167,136,130) MAD 91.0 (R42 90.6): target (167,136,130) MISSED, cause is plate size/angle in the reference.
6. **Band**: look-first finding above; band 65.87, target 52.79 MISSED.
7. **ref_c and ref_d**: look-first - ref_c top-right bright cloud/palm (199,188,185) vs dark cloud and green fronds; skyline dark round tower + bay vs STARLITE brick wall + blue glass tower. ref_d top-left bright blue sky (144,175,207)/(203,213,222) vs dark near palm fronds (4,25,25)/(51,74,80). Scene content causes outside the ref_b changes; nothing changed for them this round.

## Budget, night, parallax
- Draw calls: low 309/514, medium 428/631, high 584/590, ultra 594/914 (R42 310/412/570/571).
- 1.0 m parallax (same yaw, pitch, fov): band profile shift **+90 px** (corr 0.152); stills shots/r43/parallax_A.png, parallax_B.png.
- Night / context-loss stills: r35_phone (luma mean 0.178, max 255), r35_phone_030 (luma mean 0.248, max 255), wide_scene (luma mean 0.199, max 237), ref_b (luma mean 0.187, max 240), after_ctxloss (luma mean 0.270, max 255).

## Targets met and missed (plain words)

- 640 ref_a: MISSED, 71.826 (R42 71.807, target 71.800).
- 640 ref_b: MISSED, 41.129 (R42 41.362, target 40.500).
- 640 ref_c: MISSED, 61.977 (R42 61.983, target 61.963).
- 640 ref_d: MISSED, 70.257 (R42 70.167, target 69.954).
- 1280 ref_a: MISSED, 73.422 (R42 73.394, target 73.390).
- 1280 ref_b: MET, 41.906 (R42 42.248, target 42.000).
- 1280 ref_c: MISSED, 62.408 (R42 62.413, target 62.396).
- 1280 ref_d: MISSED, 72.117 (R42 72.029, target 71.829).
- Band rows 240-360 x 640-980: MISSED, 65.87 (R42 65.75, target 52.79).
- Tower grid strict: MISSED, 5/24 (target 24/24).
- DIXON sign-rect luma>200: MET, 1368 px (R42 343, target 1300-1500); clip>=254 0 px (target 0); max luma 240.
- OCEAN VIEW sign to (201,98,130): MISSED, R43 (212,114,151), R42 (212,114,151), ref (201,98,130).
- hero car 230-560 to (71,36,39): MET, R43 (71,42,40), R42 (70,41,40), ref (71,36,39).
- car red lamp 400-560,370-430 to (168,108,99): MET, R43 (169,106,90), R42 (169,106,90), ref (168,108,99).
- plate 276-331,527-569 to (167,136,130): MISSED, R43 (137,131,126), R42 (133,129,124), ref (167,136,130).
- road bottom-right to (27,20,18): MET, R43 (20,11,24), R42 (21,20,23), ref (27,20,18).
- road bottom-left to (51,28,29): MET, R43 (49,28,28), R42 (24,19,21), ref (51,28,29).
- blue rows246-302 to (105,96,146): MISSED, R43 (76,55,66), R42 (76,56,68), ref (105,96,146).

## Changed / measured / needed from Amrit
- Changed: `public/round18.js` (pool + streak merge, no trim), `public/round39.js` (kerb SpotLight), `public/round35.js` (tower face geometry, stone backing, key light, glyph colour, re-grab after R32 rebuild), `public/round32.js` (plate paint, tower-material ownership), `public/round31.js` (DIXON box back in the scene and moved behind the blade), `public/round9.js` (glyph tone curve inside the blade rect), `public/game.js` (r43 handles exposed, version 3.23.0).
- Measured: the tables above; full precision in `shots/r43/numbers.json`; crops in `shots/r43/crops/` (reference | R42 | R43 for car, lamps, plate, band, ocean, tower, sign, road, bottom-left).
- Needed from Amrit: (a) the band needs a real blue-lit police cruiser light bar and the foreground fishnet woman re-posed/re-lit; (b) ref_c and ref_d need the sky/cloud and skyline content changed for those presets; (c) the plate box mean vs MAD trade-off: the lift raises the box mean toward (167,136,130) but the box MAD rises above R42, so it stays reverted; (d) the tower face needs another light/stone pass to pass more grid cells (5/24 strict now, 1/9 covered-excluded).
