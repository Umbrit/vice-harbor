# Vice Harbor - Update 43 (v3.22.0), Round 42 evidence

Camera LOCKED: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. Real geometry, materials and lights only. Full proof: `shots/r42/EVIDENCE.md`, `shots/r42/numbers.json`, crops in `shots/r42/crops/`.

## Eight-pair MAD (3 reps; spread in numbers.json)

| res | pair | R42 | spread | R41 | best-ever target | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_a | 71.807 | 0.000 | 71.800 | 71.878 | MET |
| 640 | ref_b | 41.362 | 0.018 | 46.450 | 45.910 | MET |
| 640 | ref_c | 61.983 | 0.037 | 61.971 | 61.963 | MISSED |
| 640 | ref_d | 70.167 | 0.000 | 70.093 | 69.954 | MISSED |
| 1280 | ref_a | 73.394 | 0.000 | 73.399 | 73.390 | MISSED |
| 1280 | ref_b | 42.248 | 0.029 | 47.501 | 46.568 | MET |
| 1280 | ref_c | 62.413 | 0.031 | 62.428 | 62.396 | MISSED |
| 1280 | ref_d | 72.029 | 0.000 | 71.973 | 71.829 | MISSED |

- Band rows 240-360 x 640-980: **65.75** (R41 68.49; target 52.79: MISSED). Sub-bands: 240..270 64.8 (R41 75.2), 270..300 80.4 (R41 82.1), 300..330 65.5 (R41 65.3), 330..360 52.3 (R41 51.5).
- Tower grid strict: **7/24**; covered cells excluded: 5/9 (r0c0, r0c4, r1c0, r1c4, r2c0, r2c1, r2c3, r2c4, r2c5, r3c0, r3c1, r3c2, r3c3, r3c4, r3c5).
- DIXON sign-rect luma>200: **397 px**; sign peak 210; frame clip>=254: **0**; frame non-sign >200: 15043.
- Draw calls: low 310/514, medium 412/631, high 570/590, ultra 571/914.

## Regions (1280 ref_b still, mean RGB; MAD)

| region | reference | R42 | MAD R42 | R41 | MAD R41 |
|---|---|---|---|---|---|
| hotel wall upper | 131,50,70 | 123,52,64 | 57.1 | 119,59,82 | 60.0 |
| hotel wall mid | 146,65,99 | 168,62,94 | 59.5 | 115,52,81 | 75.1 |
| OCEAN VIEW sign | 201,98,130 | 212,114,151 | 61.6 | 125,50,82 | 90.1 |
| centre building 480-640 | 75,45,53 | 76,23,39 | 35.2 | 76,23,39 | 35.3 |
| DAD building 600-700 | 80,58,48 | 63,41,24 | 38.2 | 63,41,24 | 38.2 |
| palm 700-840 | 91,77,62 | 49,41,25 | 52.0 | 49,41,25 | 52.0 |
| blue-glass 760-940 | 67,60,68 | 46,49,43 | 42.9 | 46,48,41 | 43.8 |
| blue rows246-302 | 105,96,146 | 76,56,68 | 72.3 | 82,56,64 | 77.8 |
| DIXON tower 950-1280 | 64,50,53 | 46,39,36 | 36.8 | 47,40,37 | 36.9 |
| DIXON sign 1157-1205 | 109,102,96 | 95,91,84 | 40.1 | 99,104,102 | 44.4 |
| hero car 230-560 | 71,36,39 | 70,41,40 | 40.7 | 115,42,38 | 63.7 |
| car red lamp 400-560,370-430 | 168,108,99 | 169,106,90 | 84.2 | 32,15,25 | 110.6 |
| plate 276-331,527-569 | 167,136,130 | 133,129,124 | 90.6 | 136,16,24 | 93.7 |
| road bottom-left | 51,28,29 | 24,19,21 | 25.3 | 28,22,27 | 27.4 |
| road bottom-mid | 26,15,14 | 32,20,22 | 19.2 | 30,25,43 | 24.8 |
| road bottom-right | 27,20,18 | 21,20,23 | 13.4 | 46,37,33 | 26.9 |
| near right 960-1280,360-720 | 50,31,29 | 21,18,26 | 28.9 | 36,28,32 | 35.8 |

## Changes
- **Hero car** (`round32.js`): maroon `MeshPhysicalMaterial` clearcoat paint `r32-hero-paint` (0x42181d, clearcoat 0.40, clearcoatRoughness 0.55); two wide deck lamp clusters `r32-hero-lamp-clusters` (own unlit material 0.44/0.21/0.20, dark bezels); old lens slabs dimmed (`r32-hero-taillens`, `r32-hero-taillit`, `r39-taillamp`); real white plate quad `r32-hero-plate` (0.31 x 0.14 m) with dark digits "NMT V5". R39 pose kept.
- **Cruiser light bar** (`round32.js`): lens boxes `r32-hero-bar-r` (0.80, 0.72, 0.86) and `r32-hero-bar-b` (0.40, 0.52, 1.00) on a dark rack at the reference bar rows, additive glow sprites `r32-hero-bar-glow-b/r`.
- **OCEAN VIEW** (`round39.js`): R18 fascia sign and halo hidden; new unlit quad `r42-ocean-sign` 3.9 x 0.92 m at x 193.66 with a deep pink face #d03656 and large pink-white letters, no board; hotel wall vertex colours warmed.
- **DIXON tower and sign** (`round35.js`, `round32.js`, `round33.js`): tower palette and detail emissive retuned (measured change within noise; face stays near (49,41,38) vs reference (64,50,53)); `SIGN.board` [0.100, 0.080, 0.070, 0.86] - glyph colour 0.86 sits below the 0.90 white-point threshold so the glyphs tone-map through ACES instead of the 0.9985 white point (which read 202; anything above 1.008 clipped to 255).
- **Road** (`round39.js`, `round32.js`): R35 rim point lights set to 0 in the R39 tune; the additive hero glow and pool planes and calipers are hidden (not drawn); the two R18 additive road streaks under the rear of the car are hidden (the reference road there is dark); no new road light was kept (kerb light and pool tried and removed).
- **Bag**: reference bottom right shows no light bag; `r32-bag` stays dark canvas (0x231c1b).

## Met and missed
- 640 ref_a: MET, 71.807 (R41 71.800, best-ever target 71.878).
- 640 ref_b: MET, 41.362 (R41 46.450, best-ever target 45.910).
- 640 ref_c: MISSED, 61.983 (R41 61.971, best-ever target 61.963).
- 640 ref_d: MISSED, 70.167 (R41 70.093, best-ever target 69.954).
- 1280 ref_a: MISSED, 73.394 (R41 73.399, best-ever target 73.390).
- 1280 ref_b: MET, 42.248 (R41 47.501, best-ever target 46.568).
- 1280 ref_c: MISSED, 62.413 (R41 62.428, best-ever target 62.396).
- 1280 ref_d: MISSED, 72.029 (R41 71.973, best-ever target 71.829).
- Band rows 240-360 x 640-980: MISSED, 65.75 (R41 68.49, best 52.79).
- Tower grid strict: MISSED, 7/24 (target 24/24).
- DIXON sign-rect luma>200: MISSED, 397 px (R41 64, target 1300-1500); clip>=254 0 px (target 0); max luma 210.
- OCEAN VIEW sign to (201,98,130): MISSED, R42 (212,114,151), R41 (125,50,82), ref (201,98,130).
- hero car 230-560 to (71,36,39): MET, R42 (70,41,40), R41 (115,42,38), ref (71,36,39).
- car red lamp 400-560,370-430 to (168,108,99): MET, R42 (169,106,90), R41 (32,15,25), ref (168,108,99).
- plate 276-331,527-569 to (167,136,130): MISSED, R42 (133,129,124), R41 (136,16,24), ref (167,136,130).
- road bottom-right to (27,20,18): MET, R42 (21,20,23), R41 (46,37,33), ref (27,20,18).
- road bottom-left to (51,28,29): MISSED, R42 (24,19,21), R41 (28,22,27), ref (51,28,29).
- blue rows246-302 to (105,96,146): MISSED, R42 (76,56,68), R41 (82,56,64), ref (105,96,146).
