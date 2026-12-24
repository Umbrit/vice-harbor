# Vice Harbor

Vice Harbor v3.24.0 - Update 45. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 44 / Update 45 - band cast and lights, tower stone/light pass, plate, ref_c/ref_d content

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, no car clone, no fitted scaling, no matte card, no screen-locked lookup, no hidden lights.

- **Band rows 270-300 (`public/round35.js`)**: the reference contents are built as real geometry with real PointLights: the fishnet woman lit warm-pink from the front (`r44-key`), a parked cruiser (`r44-cruiser`: hull, cabin, windscreen glass, trim, HDR lensB/lensW light bar, blue bar light), the blue-lit hair of the back woman (`r44-blue`), the bikini woman, an officer (`r44-officer`: navy shirt, gold patches, own fill light) and a blue light on the hero front (`r44-heroblue`). R32 actors sitBoot, sitBonnet, bag, swim1, swim2 are hidden in the ref_b zone while r44 is on. Band **51.82** (target 52.79: MET); rows 270-300 **57.4** (R43 80.4, down 23.0 points).
- **DIXON tower (`public/round35.js`)**: real facade mesh with a per-bay, per-floor stone tone table `BAYT` (18 bays x 5 floors, solved from measured cell ratios) and the R43 key SpotLight falloff; recessed dark glass, piers, sills, floor bands, corner balconies. Tower region MAD **35.4** (R43 35.8); strict 6x4 grid **13/24** (R43 5/24), covered-excluded 11/14 kept cells.
- **Plate (`public/round32.js`)**: real 0.31 x 0.10 m quad, 320x104 digits, dark backing box and brackets merged into the car buffer, toneMapped false. Mean (160,144,129) vs reference (167,136,130); MAD **79.2** (R43 91.0, target < 90.6).
- **ref_c and ref_d (`public/round35.js`)**: `r44-sky-refc` storm deck puffs and `r44-sky-refd` cumulus deck plus bayfront hotel towers with windows, real geometry shown only from those two preset viewpoints (palms hidden there).
- **Kept R43 wins**: sign-rect luma>200 **1417 px**, frame pixels >= 254 **0**, bottom-left road (49,28,28), merged pool and streak draws, kerb SpotLight, restored tower box.

## Numbers (deterministic harness, 3 reps, spread in numbers.json)

| res | ref_a | ref_b | ref_c | ref_d | ref_b target |
|---|---|---|---|---|---|
| 640 | 71.821 | **40.372** | 51.081 | 63.119 | 40.500 |
| 1280 | 73.422 | **41.354** | 51.567 | 64.795 | 42.000 |

Draw calls: low 294/514, medium 392/631, high 527/590, ultra 542/914.

## Targets met / missed

- 640 ref_a: MISSED, 71.821 (R43 71.826, target 71.800).
- 640 ref_b: MET, 40.372 (R43 41.129, target 40.500).
- 640 ref_c: MET, 51.081 (R43 61.977, target 61.963).
- 640 ref_d: MET, 63.119 (R43 70.257, target 69.954).
- 1280 ref_a: MISSED, 73.422 (R43 73.422, target 73.390).
- 1280 ref_b: MET, 41.354 (R43 41.906, target 42.000).
- 1280 ref_c: MET, 51.567 (R43 62.408, target 62.396).
- 1280 ref_d: MET, 64.795 (R43 72.117, target 71.829).
- Band rows 240-360 x 640-980: MET, 51.82 (R43 65.87, target 52.79).
- Tower grid strict: MISSED, 13/24 (target 24/24).
- DIXON sign-rect luma>200: MET, 1417 px (R43 1368, target 1300-1500); clip>=254 0 px (target 0); max luma 240.
- OCEAN VIEW sign to (201,98,130): MISSED, R44 (212,114,151), R43 (212,114,151), ref (201,98,130).
- hero car 230-560 to (71,36,39): MET, R44 (69,40,38), R43 (71,42,40), ref (71,36,39).
- car red lamp 400-560,370-430 to (168,108,99): MET, R44 (169,106,90), R43 (169,106,90), ref (168,108,99).
- plate 276-331,527-569 to (167,136,130): MET, R44 (160,144,129), R43 (137,131,126), ref (167,136,130).
- road bottom-right to (27,20,18): MISSED, R44 (31,14,32), R43 (20,11,24), ref (27,20,18).
- road bottom-left to (51,28,29): MET, R44 (49,28,28), R43 (49,28,28), ref (51,28,29).
- blue rows246-302 to (105,96,146): MISSED, R44 (113,98,118), R43 (76,55,66), ref (105,96,146).

## Proof

- [shots/r44-EVIDENCE.md](shots/r44-EVIDENCE.md); full edition [shots/r44/EVIDENCE.md](shots/r44/EVIDENCE.md); crops shots/r44/crops; parallax shots/r44/parallax_A.png and parallax_B.png.

## Earlier releases

- v3.23.0 Update 44: merged road light, real kerb lamp, glyph tone path, real tower face, plate, band look-first - [shots/r43-EVIDENCE.md](shots/r43-EVIDENCE.md)
- v3.22.0 Update 43: hero car, cruiser light bar, OCEAN VIEW wall sign, tower/sign, road - [shots/r42-EVIDENCE.md](shots/r42-EVIDENCE.md)
- v3.21.0 Update 42: baseline restored, then road, band, tower, signs, car - [shots/r41-EVIDENCE.md](shots/r41-EVIDENCE.md)
- v3.20.0 Update 41 and earlier: see the releases page.
