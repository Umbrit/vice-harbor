# Vice Harbor

A browser and desktop (Electron) open-world street scene, built round by round against reference frame ref_06.

- **Download (Windows x64 zip):** https://vice-harbor-75dm0r.freebuff.site/download/
- **Release notes v3.21.0:** https://github.com/Umbrit/vice-harbor/releases/tag/v3.21.0
- **Proof folder:** [shots/r41](shots/r41) - [EVIDENCE.md](shots/r41/EVIDENCE.md), numbers.json, region table, cards, side-by-side crops (reference | R40 | R41)

Update 42 (v3.21.0), "baseline restored, then road, band, tower, signs, car, one change at a time": the camera is locked exactly as before (`lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`); only the scene changed, and every change that hurt another region was reverted.

## New in Update 42 (v3.21.0)

- **Baseline restored** (`round32.js`, `round35.js`, `round39.js`): hero car centre back to (199.4975, 67.4259), heading 2.8569 rad; hero ground light pool hidden again; fill light 0.14; tower emissive 1.0. 640 ref_b 46.450, 1280 ref_b 47.501; 1280 band 68.49. Hero car rect (32,23,31) -> (115,42,38) (ref (71,36,39)).
- **Cream cube on the road bottom right** (`round32.js`): the block is the tote bag mesh **`r32-bag`** (body box 0.36 x 0.30 x 0.11 m, colour 0xd9c7a8) hung from the hand-grip prop of the "bag" actor at (201.05, 67.95); it is now a dark canvas bag, colour 0x231c1b, roughness 0.85. Road bottom-right (81,67,54) -> (46,37,33) (ref (27,20,18)), MAD 51.8 -> 26.9. Near right (51,41,42) -> (36,28,32). Bottom-left (28,22,27) (ref (51,28,29)): a fill light of 0.30 raised it to (52,29,35) but raised bottom-mid to (96,53,70), so it was reverted and bottom-left stays dark.
- **Blue-lit glass band rows 246-302** (`round36.js`): the R36 wall facade was repainted warmer and brighter (band floors 5-6 blue-violet, upper floors grey-blue). With the wall ON the band mean read 85,56,70 and band MAD 66.47 (OFF 68.49), still far from the reference (105,96,146), so it is left **OFF** in the ref_b zone. Parallax with the wall ON: two stills 1.0 m apart along x shift the band profile by **+90 px** (corr 0.263) - real geometry at its depth, not a screen-locked texture.
- **DIXON tower** (`round31.js`, `round35.js`): back at the R37 street position, centre (211.57, 27.07), heading -0.2541 rad, face in px 950-1280; wall [80,64,68], dark [68,58,62], fewer lit windows (1.5 percent). Tower (45,38,36) -> (47,40,37) (ref (64,50,53)), MAD 37.7 -> 36.9; grid strict **6/24**.
- **DIXON blade sign** (`round35.js`): board now a lit mid-grey box (0.10, 0.095, 0.09); a brighter board (0.40) rendered (200,186,165) and raised the sign-rect MAD to 104.5, so it was reverted. Sign rect (61,64,67) -> (99,104,102) (ref (109,102,96)), MAD 57.3 -> 44.4; sign-rect luma>200 **64 px** (R40 60, target 1300-1500).
- **OCEAN VIEW sign** (`round39.js`): an unlit pink MeshBasicMaterial read (90,45,66), MAD 100.7, worse than the R18 material with the pink face texture, so it was reverted. OCEAN sign (111,44,82) -> (125,50,82) (ref (201,98,130)), MAD 90.3 -> 90.1.
- **Hero car lamps and plate** (`round32.js`, `round39.js`): two 0.72 x 0.15 m lens planes on the rear panel with their own dim lens material (0.50, 0.13, 0.09), red point light 0.3 cd; a weak paint emissive on mesh `r32-hero-paint` was tested and removed (it turned the car flank pink (95,52,70) against the reference road). Red-lamp patch (105,69,68) -> (32,15,25) (ref (168,108,99)), MAD 83.0 -> 110.6; plate rect (136,16,24).

## Numbers (deterministic harness, 3 reps, spread in numbers.json)

| res | ref_a | ref_b | ref_c | ref_d | ref_b target |
|---|---|---|---|---|---|
| 640 | 71.800 | **46.450** | 61.971 | 70.093 | 45.910 |
| 1280 | 73.399 | **47.501** | 62.428 | 71.973 | 46.568 |

- Band rows 240-360 x 640-980: **68.49** (R40 76.20; best 52.79: NOT MET). Sub-bands: 240..270 75.2, 270..300 82.1, 300..330 65.3, 330..360 51.5.
- Tower grid strict: **6/24**. Sign-rect luma>200: 64 px; frame clip>=254: 0. Draw calls: low 296/514, medium 400/631, high 544/590, ultra 553/914.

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

## Earlier releases

- v3.20.0 Update 41: ref_b looked at first, five regions worked - [shots/r40-EVIDENCE.md](shots/r40-EVIDENCE.md)
- v3.19.0 Update 40: the city at real size under the locked camera - [shots/r39-EVIDENCE.md](shots/r39-EVIDENCE.md)
- v3.18.0 Update 39, v3.17.0 Update 38, v3.16.0 Update 37: see the releases page.
