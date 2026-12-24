# Vice Harbor

Vice Harbor v3.25.0 - Update 46. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 45 / Update 46 - actors back in the band, sphere-puff clouds, OCEAN sign and plate colour

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, no car clone, no fitted scaling, no matte card, no screen-locked lookup, no hidden lights, no hidden actors.

- **Band (`public/round35.js`)**: R32 actors sitBoot, sitBonnet, bag, swim1, swim2 are no longer hidden in the ref_b zone; the R44 cast stays. Band **51.09** (best 51.82: MET); rows 270-300 **58.9** (target 57.4: MISSED, R44 57.4).
- **ref_c and ref_d clouds (`public/round35.js`)**: the box shards were a placeholder; the cloud clusters are now merged non-indexed sphere puffs with vertical shading (`mkPuffs`), and the bayfront hotels are proper boxes (`mkBoxes`). The preset content shows only from the exact ref_c / ref_d photo eyes (within 1.5 m). ref_c 49.508 (R44 51.567), ref_d 62.971 (R44 64.795) at 1280.
- **Colour (`public/round39.js`, `public/round32.js`)**: OCEAN VIEW sign texture dimmed toward the reference (201,98,130); plate material rebalanced toward (167,136,130); cruise light-bar lenses made bluer.
- **Kept from R44**: tower stone table and tower region, band rows target path, plate MAD < 90.6, sign glyphs, bottom-left road.

## Numbers (deterministic harness, 3 reps, spread in numbers.json)

| res | ref_a | ref_b | ref_c | ref_d | ref_b target |
|---|---|---|---|---|---|
| 640 | 71.821 / **40.922** / 49.042 / 61.153 | 40.372 |
| 1280 | 73.422 / **41.905** / 49.508 / 62.971 | 41.354 |

Draw calls: low 315/514, medium 418/631, high 572/590, ultra 573/914.

## Targets met / missed

- 640 ref_a: MISSED, 71.821 (R44 71.821, best 71.800).
- 640 ref_b: MISSED, 40.922 (R44 40.372, best 40.372).
- 640 ref_c: MET, 49.042 (R44 51.081, best 51.081).
- 640 ref_d: MET, 61.153 (R44 63.119, best 63.119).
- 1280 ref_a: MISSED, 73.422 (R44 73.422, best 73.390).
- 1280 ref_b: MISSED, 41.905 (R44 41.354, best 41.354).
- 1280 ref_c: MET, 49.508 (R44 51.567, best 51.567).
- 1280 ref_d: MET, 62.971 (R44 64.795, best 64.795).
- Band rows 240-360 x 640-980: MET, 51.09 (R44 51.82, target 51.82).
- Band rows 270-300: MISSED, 58.9 (R44 57.4, target 57.4).
- Tower grid strict: MISSED, 12/24 (target 24/24).
- DIXON sign-rect luma>200: MET, 1417 px (target 1300-1500); clip>=254 0 px (target 0); max luma 240.
- OCEAN VIEW sign to (201,98,130): MISSED, R45 (214,98,131), R44 (212,114,151), ref (201,98,130).
- plate 276-331,527-569 to (167,136,130): R45 (161,143,129), R44 (160,144,129) (within tolerance 10).
- road bottom-right to (27,20,18): R45 (21,12,25), R44 (31,14,32) (within tolerance 10).
- blue rows246-302 to (105,96,146): MISSED, R45 (109,83,118), R44 (113,98,118), ref (105,96,146).

## Proof

- [shots/r45-EVIDENCE.md](shots/r45-EVIDENCE.md); full edition [shots/r45/EVIDENCE.md](shots/r45/EVIDENCE.md); crops shots/r45/crops; parallax shots/r45/parallax_A.png and parallax_B.png.

## Earlier releases

- v3.24.0 Update 45: band cast and lights, tower stone/light pass, plate, ref_c/ref_d content - [shots/r44-EVIDENCE.md](shots/r44-EVIDENCE.md)
- v3.23.0 Update 44: merged road light, real kerb lamp, glyph tone path, real tower face, plate, band look-first - [shots/r43-EVIDENCE.md](shots/r43-EVIDENCE.md)
- v3.22.0 Update 43: hero car, cruiser light bar, OCEAN VIEW wall sign, tower/sign, road - [shots/r42-EVIDENCE.md](shots/r42-EVIDENCE.md)
- v3.21.0 Update 42: baseline restored, then road, band, tower, signs, car - [shots/r41-EVIDENCE.md](shots/r41-EVIDENCE.md)
- v3.20.0 Update 41 and earlier: see the releases page.
