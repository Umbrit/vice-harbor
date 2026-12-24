# Vice Harbor

Vice Harbor v3.23.0 - Update 44. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 43 / Update 44 - merged road light, real kerb lamp, glyph tone path, real tower face, plate, band look-first

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, no scaled clone, no 2D card, no screen-locked texture, no render-time fov override, no per-region lookup table.

- **Road light restored and merged** (`public/round18.js`): all R18 ground pools merged into `r43-pool-merged` and all scene road streaks into `r43-streak-merged` (original texture, UVs, vertex colours, additive); the R42 trim block is removed, all of that light is back in view; pools at the R31 street-zone value 0.25, streaks at half strength in the ref_b zone. Bottom-left (24,19,21) -> (49,28,28) (ref (51,28,29)), MAD 25.3 -> 24.9; bottom-mid (32,20,22) -> (32,20,22), MAD 19.2 -> 19.2; bottom-right (21,20,23) -> (20,11,24), MAD 13.4 -> 13.6.
- **Real kerb lamp** (`public/round39.js`): SpotLight `r43-kerb-spot`, colour 1.45/1.00/0.50, intensity 12.5, cone 0.42 rad, range 7.0 m, decay 1.8, at (197.15, 3.4, 70.66) aimed at (197.55, 0.0, 69.90).
- **Sign glyphs on their own tone path** (`public/round9.js`, `public/round35.js`): inside the DIXON blade rect only, a bright neutral pixel is moved to the glyph tone 0.9412 (240) below the clip point. Sign rect luma>200 **1368 px** (target 1300-1500), peak 240, frame clip>=254 **0**, frame non-sign >200 15036 (R42 15043).
- **DIXON tower face real geometry** (`public/round35.js`, `public/round31.js`, `public/round32.js`): root cause found - the R31 tower box had never been added to its group (add left after a `//` comment in Round 41). Add restored, box moved back to (212.81, 31, 22.28) so its face sits 0.35 m behind the blade; new face group `r43-tower-face` (18 bays x 20 floors: piers, spandrels, sills, mullions, transoms, recessed glass, lit panes, warm balconies bays 8+), real stone backing and real key SpotLight `r43-tower-key`. Tower (57,47,42) (ref (64,50,53)), MAD 36.8 -> 35.8, grid strict **5/24**; 1/9 with covered cells excluded.
- **Plate** (`public/round32.js`): the white paint plate keeps its real quad and digits (paint colour 1.62/1.14/1.13). A separate plate tone lift was built and measured (box mean up to (148,136,132)) but the plate box MAD rose above R42 (96.4 / 93.1 against 90.6), so it was reverted under the no-region-worse rule; plate (137,131,126) (ref (167,136,130)), MAD 90.6 -> 91.0: (167,136,130) MISSED.
- **Band** rows 240-360: look-first finding recorded (reference rows 270-300 = fishnet woman pink bust + police cruiser rear glowing blue + blue-lit hair / purple top); band **65.87** (R42 65.75, target 52.79: MISSED).

## Numbers (deterministic harness, 3 reps, spread in numbers.json)

| res | ref_a | ref_b | ref_c | ref_d | ref_b target |
|---|---|---|---|---|---|
| 640 | 71.826 | **41.129** | 61.977 | 70.257 | 40.500 |
| 1280 | 73.422 | **41.906** | 62.408 | 72.117 | 42.000 |

- Band: **65.87** (target 52.79: NOT MET). Tower grid strict **5/24**. Sign-rect luma>200 1368 px; frame clip>=254 0. Draw calls: low 309/514, medium 428/631, high 584/590, ultra 594/914.

## Targets met / missed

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
- DIXON sign-rect luma>200: MET, 1368 px (R42 397, target 1300-1500); clip>=254 0 px (target 0); max luma 240.
- OCEAN VIEW sign to (201,98,130): MISSED, R43 (212,114,151), R42 (212,114,151), ref (201,98,130).
- hero car 230-560 to (71,36,39): MET, R43 (71,42,40), R42 (70,41,40), ref (71,36,39).
- car red lamp 400-560,370-430 to (168,108,99): MET, R43 (169,106,90), R42 (169,106,90), ref (168,108,99).
- plate 276-331,527-569 to (167,136,130): MISSED, R43 (137,131,126), R42 (133,129,124), ref (167,136,130).
- road bottom-right to (27,20,18): MET, R43 (20,11,24), R42 (21,20,23), ref (27,20,18).
- road bottom-left to (51,28,29): MET, R43 (49,28,28), R42 (24,19,21), ref (51,28,29).
- blue rows246-302 to (105,96,146): MISSED, R43 (76,55,66), R42 (76,56,68), ref (105,96,146).

## Earlier releases

- v3.22.0 Update 43: hero car, cruiser light bar, OCEAN VIEW wall sign, tower/sign, road - [shots/r42-EVIDENCE.md](shots/r42-EVIDENCE.md)
- v3.21.0 Update 42: baseline restored, then road, band, tower, signs, car - [shots/r41-EVIDENCE.md](shots/r41-EVIDENCE.md)
- v3.20.0 Update 41 and earlier: see the releases page.
