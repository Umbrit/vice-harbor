# Vice Harbor Round 41 (Update 42, v3.21.0)

Camera locked, unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, no scaled clone, no 2D card, no screen-locked texture, no render-time fov override, no per-region lookup table.

## What changed
- **Baseline restored** (`round32.js`): hero car pose back to centre (199.4975, 67.4259), heading 2.8569 rad; hero ground pool kept at 0.0 (a 0.30 pool lit the car flank and foreground road to (95,52,70) against the reference (26,14,14), costing 1.27 whole-frame MAD at 640); `tailLit` keeps its own dim lens material (0.50, 0.13, 0.09).
- **Road bottom-right cream cube**: the mesh is the tote bag **`r32-bag`** (body box 0.36 x 0.30 x 0.11 m, colour 0xd9c7a8) hung from the hand-grip prop of the "bag" actor at (201.05, 67.95); now a dark canvas bag, colour 0x231c1b, roughness 0.85. Road bottom-right 81,67,54 -> 46,37,33 (ref 27,20,18), MAD 51.8 -> 26.9. Near right 51,41,42 -> 36,28,32, MAD 46.3 -> 35.8.
- **Road bottom-left**: 28,22,27 (ref 51,28,29), MAD 32.7 -> 27.4. A fill light of 0.30 raised it to (52,29,35) but raised bottom-mid to (96,53,70), so it was reverted; bottom-left stays too dark.
- **Blue-lit glass band rows 246-302** (`round36.js`): wall facade repainted warmer/brighter and tested ON. Band mean with the wall ON (85,56,70) vs reference (105,96,146); band rows 240-360 MAD 66.47 ON vs 68.49 OFF; glass block above (61,58,108) vs reference (67,60,68), MAD 49.4 ON vs 43.8 OFF (a worse region). Target not reached: wall left **OFF** in ref_b. Parallax with the wall ON: two stills with the eye 1.0 m apart along x (200.26 -> 201.26) at the same yaw, pitch and fov shift the band profile (rows 246-302, cols 560-1100) by **+90 px** (corr 0.263): real geometry at its depth.
- **DIXON tower** (`round31.js`, `round35.js`): back at (211.57, 27.07), heading -0.2541 rad, face in px 950-1280; wall [80,64,68], dark [68,58,62], strip [100,80,80], lit fraction 1.5 percent. Tower 45,38,36 -> 47,40,37 (ref 64,50,53), MAD 37.7 -> 36.9; grid strict **6/24** (R40 5/24).
- **DIXON blade sign** (`round35.js`): board a lit mid-grey box (0.10, 0.095, 0.09); a brighter board (0.40) rendered (200,186,165) and raised the sign-rect MAD to 104.5, so it was reverted. Sign rect 61,64,67 -> 99,104,102 (ref 109,102,96), MAD 57.3 -> 44.4; sign-rect luma>200 **64 px** (R40 60, target 1300-1500: MISSED), clip>=254 0, max luma 203.
- **OCEAN VIEW sign** (`round39.js`): an unlit pink MeshBasicMaterial read (90,45,66), MAD 100.7 (worse than the R18 material with the pink face texture), so it was reverted. OCEAN sign 111,44,82 -> 125,50,82 (ref 201,98,130), MAD 90.3 -> 90.1.
- **Hero car** (`round32.js`, `round39.js`): two 0.72 x 0.15 m lens planes with their own dim lens material, red point light 0.3 cd; a weak paint emissive was tested and removed (it turned the car flank pink (95,52,70)). Car rect 32,23,31 -> 115,42,38 (ref 71,36,39), MAD 44.1 -> 63.7 (R39 71.9); red-lamp patch 32,15,25 (ref 168,108,99), MAD 83.0 -> 110.6 (R39 112.5); plate rect 136,16,24 (ref 167,136,130), MAD 140.9 -> 93.7.
- **Files**: `public/round31.js`, `round32.js`, `round35.js`, `round36.js`, `round39.js`, `game.js` (APP_VERSION 3.21.0).

## Regions (1280 ref_b still r41aft1280_ship_ref_b_r1.png)
| region | reference | R39 | R40 | R41 | MAD R39 | MAD R40 | MAD R41 |
|---|---|---|---|---|---|---|---|
| hotel wall upper | 131,50,70 | 119,59,82 | 119,57,81 | 119,59,82 | 60.0 | 59.8 | 60.0 |
| hotel wall mid | 146,65,99 | 110,47,77 | 101,44,75 | 115,52,81 | 75.9 | 73.2 | 75.1 |
| OCEAN VIEW sign | 201,98,130 | 110,35,69 | 111,44,82 | 125,50,82 | 95.0 | 90.3 | 90.1 |
| centre building 480-640 | 75,45,53 | 76,23,39 | 69,22,31 | 76,23,39 | 35.2 | 37.0 | 35.3 |
| DAD building 600-700 | 80,58,48 | 63,41,24 | 46,27,17 | 63,41,24 | 38.2 | 37.5 | 38.2 |
| palm 700-840 | 91,77,62 | 50,41,25 | 49,41,25 | 49,41,25 | 52.0 | 52.0 | 52.0 |
| blue-glass 760-940 | 67,60,68 | 46,48,41 | 46,48,41 | 46,48,41 | 43.8 | 43.8 | 43.8 |
| blue rows246-302 | 105,96,146 | 82,56,64 | 57,46,39 | 82,56,64 | 77.8 | 87.4 | 77.8 |
| DIXON tower 950-1280 | 64,50,53 | 43,36,35 | 45,38,36 | 47,40,37 | 38.1 | 37.7 | 36.9 |
| DIXON sign 1157-1205 | 109,102,96 | 54,57,60 | 61,64,67 | 99,104,102 | 61.7 | 57.3 | 44.4 |
| hero car 230-560 | 71,36,39 | 123,55,43 | 32,23,31 | 115,42,38 | 71.9 | 44.1 | 63.7 |
| car red lamp 400-560,370-430 | 168,108,99 | 35,18,26 | 105,69,68 | 32,15,25 | 112.5 | 83.0 | 110.6 |
| plate 276-331,527-569 | 167,136,130 | 136,16,24 | 0,3,8 | 136,16,24 | 93.8 | 140.9 | 93.7 |
| road bottom-left | 51,28,29 | 29,22,27 | 11,12,19 | 28,22,27 | 27.3 | 32.7 | 27.4 |
| road bottom-mid | 26,15,14 | 30,25,43 | 88,58,56 | 30,25,43 | 24.8 | 49.7 | 24.8 |
| road bottom-right | 27,20,18 | 81,67,54 | 81,67,54 | 46,37,33 | 51.8 | 51.8 | 26.9 |
| near right 960-1280,360-720 | 50,31,29 | 51,40,41 | 51,41,42 | 36,28,32 | 46.2 | 46.3 | 35.8 |

## Four pairs (deterministic harness, 3 reps, tier high, SwiftShader)
| res | pair | R39 | R40 | R41 | spread | best-ever target | verdict |
|---|---|---|---|---|---|---|---|
| 640 | ref_a | 71.878 | 71.927 | **71.800** | 0.0000 | <= 71.878 | MET |
| 640 | ref_b | 48.689 | 50.024 | **46.450** | 0.0643 | <= 45.910 | MISSED |
| 640 | ref_c | 61.963 | 62.003 | **61.971** | 0.0000 | <= 61.963 | MISSED |
| 640 | ref_d | 69.954 | 70.073 | **70.093** | 0.0000 | <= 69.954 | MISSED |
| 1280 | ref_a | 73.485 | 73.390 | **73.399** | 0.0000 | <= 73.390 | MISSED |
| 1280 | ref_b | 49.823 | 49.899 | **47.501** | 0.0268 | <= 46.568 | MISSED |
| 1280 | ref_c | 62.396 | 62.434 | **62.428** | 0.0033 | <= 62.396 | MISSED |
| 1280 | ref_d | 71.866 | 72.008 | **71.973** | 0.0000 | <= 71.829 | MISSED |

## Band, tower grid, white, budget
- Band rows 240-360 x 640-980: **68.49** (R40 76.20; best 52.79: MISSED). Sub-bands: 240..270 75.2 (R40 86.1), 270..300 82.1 (R40 89.5), 300..330 65.3 (R40 68.2), 330..360 51.5 (R40 61.0).
- Tower grid strict (every channel mean within 10): **6/24** (target 24/24: MISSED). Misses: r0c0 r0c1 r0c3 r0c5 r1c0 r1c1 r1c4 r1c5 r2c0 r2c1 r2c3 r2c4 r2c5 r3c0 r3c1 r3c2 r3c3 r3c5.
- White: sign-rect luma>200 64 px (R40 60), frame clip>=254 0, max luma 203, frame non-sign >200 9746; OCEAN rect >200 1915, max 225.6.
- Draw calls: low 296/514, medium 400/631, high 544/590, ultra 553/914. Night stills and forced context loss/restore: see shots/r41/ in the workspace (r41-proof.png, r41proof_*.png).

## Targets met / missed
- 640 ref_a: MET, 71.800 (R40 71.927, best-ever target 71.878).
- 640 ref_b: MISSED, 46.450 (R40 50.024, best-ever target 45.910).
- 640 ref_c: MISSED, 61.971 (R40 62.003, best-ever target 61.963).
- 640 ref_d: MISSED, 70.093 (R40 70.073, best-ever target 69.954).
- 1280 ref_a: MISSED, 73.399 (R40 73.390, best-ever target 73.390).
- 1280 ref_b: MISSED, 47.501 (R40 49.899, best-ever target 46.568).
- 1280 ref_c: MISSED, 62.428 (R40 62.434, best-ever target 62.396).
- 1280 ref_d: MISSED, 71.973 (R40 72.008, best-ever target 71.829).
- Band rows 240-360 x 640-980: MISSED, 68.49 (R40 76.20, best 52.79).
- Tower grid strict: MISSED, 6/24 (target 24/24).
- DIXON sign-rect luma>200: MISSED, 64 px (R40 60, target 1300-1500); clip>=254 0 px (target 0); max luma 203.
- OCEAN VIEW sign to (201,98,130): MISSED, R41 (125,50,82), R40 (111,44,82), ref (201,98,130).
- hero car 230-560 to (71,36,39): MISSED, R41 (115,42,38), R40 (32,23,31), ref (71,36,39).
- car red lamp 400-560,370-430 to (168,108,99): MISSED, R41 (32,15,25), R40 (105,69,68), ref (168,108,99).
- plate 276-331,527-569 to (167,136,130): MISSED, R41 (136,16,24), R40 (0,3,8), ref (167,136,130).
- road bottom-right to (27,20,18): MISSED, R41 (46,37,33), R40 (81,67,54), ref (27,20,18).
- road bottom-left to (51,28,29): MISSED, R41 (28,22,27), R40 (11,12,19), ref (51,28,29).
- blue rows246-302 to (105,96,146): MISSED, R41 (82,56,64), R40 (57,46,39), ref (105,96,146).

## Proof in the workspace
`shots/r41/`: `EVIDENCE.md`, `REGION_TABLE.md`, `numbers.json`, `attempts.json`, `parallax.json`, `frames/r41aft{640,1280}_ship_ref_{a..d}_r{1,2,3}.png`, `crops/{tower,sign,ocean,car,road,band}.png` (reference | R40 | R41), `r41-regions.png`, `r41-numbers.png`, `r41-tower.png`, `r41-band.png`, `r41-proof.png`, `parallax_A.png`, `parallax_B.png`, `probe_v41c.png`.
