# Vice Harbor

A browser and desktop (Electron) open-world street scene, built round by round against reference frame ref_06.

- **Download (Windows x64 zip):** https://vice-harbor-75dm0r.freebuff.site/download/
- **Release notes v3.22.0:** https://github.com/Umbrit/vice-harbor/releases/tag/v3.22.0
- **Proof folder:** [shots/r42](shots/r42) - [EVIDENCE.md](shots/r42/EVIDENCE.md), numbers.json, region table, side-by-side crops (reference | R41 | R42)

Update 43 (v3.22.0), "hero car, cruiser light bar, OCEAN VIEW wall sign, tower/sign, road": the camera is locked exactly as before (`lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`); only the scene changed.

## New in Update 43 (v3.22.0)

- **Hero car** (`round32.js`, `round39.js`): dark maroon clearcoat paint `r32-hero-paint` (`MeshPhysicalMaterial`, 0x42181d, clearcoat 0.40, clearcoatRoughness 0.55); two wide deck lamp clusters `r32-hero-lamp-clusters` with their own unlit material (0.44, 0.21, 0.20) and dark bezels; old lens slabs dimmed; real white plate quad `r32-hero-plate` (0.31 x 0.14 m) with dark digits "NMT V5"; R39 pose kept. Car (115,42,38) -> (70,41,40) (ref (71,36,39)), MAD 63.7 -> 40.7; red-lamp patch (32,15,25) -> (169,106,90) (ref (168,108,99)), MAD 110.6 -> 84.2; plate rect (136,16,24) -> (133,129,124) (ref (167,136,130)), MAD 93.7 -> 90.6.
- **Cruiser light bar in the band** (`round32.js`): the parked cruiser is the R32 hero car at the kerb; its roof bar is now two real lens boxes `r32-hero-bar-r` (warm white) and `r32-hero-bar-b` (blue) on a dark rack with two additive glow sprites at the reference bar position. Band (61,44,51) -> (58,44,53) (ref (96,82,122)), MAD 68.49 -> 65.75 (best 52.79: NOT MET); sub-bands 240..270 64.8, 270..300 80.4, 300..330 65.5, 330..360 52.3. Parallax 1 m: **+90 px** (corr 0.162).
- **OCEAN VIEW** (`round39.js`): the R18 dark board and frame are gone from view; a new unlit quad `r42-ocean-sign` (3.9 x 0.92 m) shows a deep pink face (#d03656) with large pink-white letters directly on the pink, no board; the wall colours near it are warmed. OCEAN sign (125,50,82) -> (212,114,151) (ref (201,98,130)), MAD 90.1 -> 61.6.
- **DIXON tower and blade sign** (`round35.js`, `round32.js`, `round33.js`): the tower palette and detail emissive were retuned, but the measured change on the tower face was within noise: (46,39,36) against reference (64,50,53) (MISSED), grid strict **7/24**. Blade sign glyph colour 0.86 (`SIGN.board`) now sits below the 0.90 white-point threshold and tone-maps through ACES: sign rect (99,104,102) -> (95,91,84) (ref (109,102,96)), MAD 44.4 -> 40.1; sign-rect luma>200 **397 px**, peak 210, frame clip>=254 **0**, frame non-sign >200 15043.
- **Road** (`round39.js`): the R35 rim point lights are set to 0 in the R39 tune; the additive hero glow and pool planes, the calipers and the two R18 road streaks under the car are hidden (the reference road there is dark). Bottom-left (28,22,27) -> (24,19,21) (ref (51,28,29)), MAD 27.4 -> 25.3; bottom-mid (30,25,43) -> (32,20,22) (ref (26,15,14)), MAD 24.8 -> 19.2; bottom-right (46,37,33) -> (21,20,23), MAD 26.9 -> 13.4.

## Numbers (deterministic harness, 3 reps, spread in numbers.json)

| res | ref_a | ref_b | ref_c | ref_d | ref_b target |
|---|---|---|---|---|---|
| 640 | 71.807 | **41.362** | 61.983 | 70.167 | 45.910 |
| 1280 | 73.394 | **42.248** | 62.413 | 72.029 | 46.568 |

- Band rows 240-360 x 640-980: **65.75** (R41 68.49; best 52.79: NOT MET). Sub-bands: 240..270 64.8, 270..300 80.4, 300..330 65.5, 330..360 52.3.
- Tower grid strict: **7/24**. Sign-rect luma>200: 397 px; frame clip>=254: 0. Draw calls: low 310/514, medium 412/631, high 570/590, ultra 571/914.

## Targets met / missed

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

## Earlier releases

- v3.21.0 Update 42: baseline restored, then road, band, tower, signs, car - [shots/r41-EVIDENCE.md](shots/r41-EVIDENCE.md)
- v3.20.0 Update 41: ref_b looked at first, five regions worked - [shots/r40-EVIDENCE.md](shots/r40-EVIDENCE.md)
- v3.19.0 Update 40 and earlier: see the releases page.
