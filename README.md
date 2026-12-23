# Vice Harbor

A browser and desktop (Electron) open-world street scene, built round by round against reference frame ref_06.

- **Download (Windows x64 zip):** https://vice-harbor-75dm0r.freebuff.site/download/
- **Release notes v3.20.0:** https://github.com/Umbrit/vice-harbor/releases/tag/v3.20.0
- **Proof folder:** [shots/r40](shots/r40) - [EVIDENCE.md](shots/r40/EVIDENCE.md), numbers.json, region table, cards, side-by-side crops for the five regions

Update 41 (v3.20.0), "ref_b looked at first, five regions worked one at a time": the camera is locked exactly as in R39 (`lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`); only the scene changed.

## New in Update 41 (v3.20.0)

- **Hero car** (`round32.js`, `round39.js`): moved to a real distance behind the camera, centre (198.65, 70.66), heading 0.471 rad, rear panel about 3.1 m from the eye. Two 0.72 x 0.15 m lamp lenses on the rear panel (local x +/-0.52, y 0.905, z -2.388), own dim lens material (no HDR brake material), red point light 0.3 cd, ground pool off. Car rect (123,55,43) -> (32,23,31) (ref (71,36,39)); red-lamp patch (400-560, 370-430) (35,18,26) -> (105,69,68) (ref (168,108,99)).
- **OCEAN VIEW sign** (`round39.js`): dark backing board removed, sign texture background wall pink `#d8578f` with a white core, emissive 5.0, halo capped at 0.12. Sign rect (110,35,69) -> (111,44,82) (ref (201,98,130)).
- **DIXON tower + blade sign** (`round35.js`, `round39.js`): tower wall lifted to [74,61,62], dark [64,54,56], fewer/smaller lit windows (3 percent), tower emissive 1.5; R18 palm moved from z 33 to z 20; blade white point 0.9985. Tower mean (43,36,35) -> (45,38,36) (ref (64,50,53)); sign rect (54,57,60) -> (61,64,67) (ref (109,102,96)); sign-rect luma>200 60 px (target 1300-1500).
- **Road and lower right:** R36 blue-glass wall retuned (grey-blue upper floors, blue band floors 5-6) and tested on: read (20,31,89) upper and (5,12,59) band vs reference (67,60,68) and (76,94,176), left OFF in ref_b. Road light pool removed. Road bottom-mid (30,25,43) -> (88,58,56) (ref (26,15,14)); bottom-left (29,22,27) -> (11,12,19) (ref (51,28,29)); bottom-right (81,67,54) -> (81,67,54) (ref (27,20,18)); blue rows 246-302 (82,56,64) -> (57,46,39) (ref (105,96,146)).

## Numbers (deterministic harness, 3 reps, spread in numbers.json)

| res | ref_a | ref_b | ref_c | ref_d | ref_b target |
|---|---|---|---|---|---|
| 640 | 71.927 | **50.024** | 62.003 | 70.073 | 45.910 |
| 1280 | 73.390 | **49.899** | 62.434 | 72.008 | 46.568 |

- Band rows 240-360 x 640-980: **76.20** (R39 68.48; target <= 52.79: NOT MET). Sub-bands: 240..270 86.1, 270..300 89.5, 300..330 68.2, 330..360 61.0.
- Tower grid strict: **5/24** (R39 5/24). Deltas for every miss are in EVIDENCE.md. Sign-rect luma>200: 60 px, clip>=254: 0.
- Draw calls: low 307/514, medium 417/631, high 577/590, ultra 576/914. Night check and context-loss guard: see shots/r40/EVIDENCE.md.

## Targets met / missed

- 640 ref_a: MISSED, 71.927 (R39 71.878, target <= 71.878).
- 640 ref_b: MISSED, 50.024 (R39 48.689, target <= 45.910).
- 640 ref_c: MISSED, 62.003 (R39 61.963, target <= 61.963).
- 640 ref_d: MISSED, 70.073 (R39 69.954, target <= 69.954).
- 1280 ref_a: MET, 73.390 (R39 73.485, target <= 73.485).
- 1280 ref_b: MISSED, 49.899 (R39 49.823, target <= 46.568).
- 1280 ref_c: MISSED, 62.434 (R39 62.396, target <= 62.396).
- 1280 ref_d: MISSED, 72.008 (R39 71.866, target <= 71.866).
- Band rows 240-360 x 640-980: MISSED, 76.20 (R39 68.48, target <= 52.79).
- Tower grid strict: MISSED, 5/24 (target 24/24; R39 5/24).
- DIXON sign-rect luma>200: MISSED, 60 px (target 1300-1500); clip>=254: 0 px (target 0); max luma 203.
- OCEAN sign to (201,98,130): MISSED, R40 ([111, 44, 82]), R39 ([110, 35, 69]).
- Hero car body to (71,36,39): MISSED, R40 ([32, 23, 31]), R39 ([123, 55, 43]).
- Car red-lamp patch to (168,108,99): MISSED, R40 ([105, 69, 68]), R39 ([35, 18, 26]).
- Plate white digits to (167,136,130): MISSED, R40 ([0, 3, 8]), R39 ([136, 16, 24]); frame white pixels luma>200 in the car rect 0.
- Road bottom-right to (27,20,18): MISSED, R40 ([81, 67, 54]), R39 ([81, 67, 54]).
- Road bottom-left to (51,28,29): MISSED, R40 ([11, 12, 19]), R39 ([29, 22, 27]).
- Blue-lit glass band rows 246-302 to (76,94,176): MISSED, R40 ([57, 46, 39]), R39 ([82, 56, 64]).

## Earlier releases

- v3.19.0 Update 40: the city at real size under the locked camera - [shots/r39-EVIDENCE.md](shots/r39-EVIDENCE.md)
- v3.18.0 Update 39, v3.17.0 Update 38, v3.16.0 Update 37: see the releases page.
