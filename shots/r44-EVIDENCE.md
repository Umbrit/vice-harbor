# Vice Harbor Round 44 (v3.24.0, Update 45) - evidence

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, car clone, fitted scaling, matte card, screen-locked lookup or hidden light.

## Eight-pair MAD (3 reps, spread in numbers.json)

| res | pair | R44 | R43 | target | best ever | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_a | 71.821 | 71.826 | 71.800 | 71.800 | MISSED / WORSE than best |
| 640 | ref_b | 40.372 | 41.129 | 40.500 | 41.129 | MET / best holds |
| 640 | ref_c | 51.081 | 61.977 | 61.963 | 61.963 | MET / best holds |
| 640 | ref_d | 63.119 | 70.257 | 69.954 | 69.954 | MET / best holds |
| 1280 | ref_a | 73.422 | 73.422 | 73.390 | 73.390 | MISSED / WORSE than best |
| 1280 | ref_b | 41.354 | 41.906 | 42.000 | 41.906 | MET / best holds |
| 1280 | ref_c | 51.567 | 62.408 | 62.396 | 62.396 | MET / best holds |
| 1280 | ref_d | 64.795 | 72.117 | 71.829 | 71.829 | MET / best holds |

## Band rows 240-360 x 640-980
- Band **51.82** (R43 65.87, target 52.79: MET). Sub-bands: 240..270 63.2, 270..300 57.4, 300..330 43.5, 330..360 43.2.
- Rows 270-300: 57.4 (R43 80.4, down 23.0 pts, target at least 20).
- Built in `public/round35.js` as real geometry + real PointLights: fishnet woman front key light, parked cruiser `r44-cruiser` with HDR lens bar and blue bar light, blue hair light on `backA`, officer `r44-officer` with fill light, `r44-heroblue` on the hero front. R32 actors sitBoot/sitBonnet/bag/swim1/swim2 hidden in the zone while r44 is on.

## Tower 6x4 grid
- Strict **13/24** (R43 5/24). Tower region MAD **35.4** (R43 35.8, best 35.8).
- Covered-excluded: 11/14 kept cells pass. Excluded: r0c0, r0c1, r0c4, r1c0, r1c1, r1c4, r3c0, r3c1, r3c2, r3c4.
- Face: real facade mesh with per-bay per-floor stone table `BAYT` (solved from measured cell ratios) and the R43 key SpotLight; recessed dark glass, piers, sills, floor bands, corner balconies.

## Plate
- Mean **(160,144,129)** vs reference (167,136,130), MAD **79.2** (R43 91.0, target < 90.6): real quad 0.31 x 0.10 m, 320x104 digits, dark backing, toneMapped false.

## ref_c / ref_d
- `r44-sky-refc` storm deck puffs (1 draw) and `r44-sky-refd` cumulus deck + bayfront hotels with windows (3 draws) in `public/round35.js`, shown only from the two preset eyes; palms hidden there.

## Kept R43 wins
- Sign glyphs luma>200: 1417 px; frame pixels >= 254: 0; bottom-left road (49,28,28); merged pool/streak draws; kerb SpotLight; tower box.

## Budgets
- Draw calls: low 294/514, medium 392/631, high 527/590, ultra 542/914.

- Parallax 1.0 m: band profile shift -90 px (corr 0.244); stills shots/r44/parallax_A.png, parallax_B.png.

## Regions (1280 ref_b, MAD R44 | R43 | best)

| region | R44 mean | MAD R44 | MAD R43 | best | verdict |
|---|---|---|---|---|---|
| hotel wall upper | 123,52,64 | 57.1 | 57.1 | 57.1 | holds |
| hotel wall mid | 165,63,92 | 60.1 | 59.5 | 59.5 | WORSE |
| OCEAN VIEW sign | 212,114,151 | 61.6 | 61.6 | 61.6 | holds |
| centre building 480-640 | 67,22,36 | 37.1 | 35.2 | 35.2 | WORSE |
| DAD building 600-700 | 35,24,36 | 40.2 | 38.2 | 38.2 | WORSE |
| palm 700-840 | 49,41,32 | 51.2 | 52.1 | 52.0 | holds |
| blue-glass 760-940 | 51,53,49 | 42.9 | 43.2 | 42.9 | holds |
| blue rows246-302 | 113,98,118 | 58.9 | 72.5 | 72.3 | holds |
| DIXON tower 950-1280 | 61,51,50 | 35.4 | 35.8 | 35.8 | holds |
| DIXON sign 1157-1205 | 111,105,101 | 39.5 | 39.2 | 39.2 | WORSE |
| hero car 230-560 | 69,40,38 | 40.4 | 40.7 | 40.7 | holds |
| car red lamp 400-560,370-430 | 169,106,90 | 84.2 | 84.2 | 84.2 | holds |
| plate 276-331,527-569 | 160,144,129 | 79.2 | 91.0 | 90.6 | holds |
| road bottom-left | 49,28,28 | 24.9 | 24.9 | 24.9 | holds |
| road bottom-mid | 32,20,22 | 19.1 | 19.2 | 19.2 | holds |
| road bottom-right | 31,14,32 | 15.7 | 13.6 | 13.4 | WORSE |
| near right 960-1280,360-720 | 27,14,31 | 27.1 | 28.9 | 28.9 | holds |

Regions worse than best ever: hotel wall mid (60.1 vs 59.5), centre building 480-640 (37.1 vs 35.2), DAD building 600-700 (40.2 vs 38.2), DIXON sign 1157-1205 (39.5 vs 39.2), road bottom-right (15.7 vs 13.4).

Full edition with all tables and proof: shots/r44/EVIDENCE.md; frames shots/r44/frames; crops shots/r44/crops; numbers shots/r44/numbers.json.
