# Vice Harbor

Vice Harbor v3.28.0 - Update 49. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 48 / Update 49 - honest all-bodies lines, split materials, tower region and band improved

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No body removed, no head moved, no cell excluded.

- **Region provenance (`shots/r48/REGION_LINES.md`)**: every region best-ever at 640 and 1280 with its frame; R42/R43 drew no R32 actors and R44 hid five, so those bests are struck off and the lines are the best R45-R47 all-bodies values.
- **Material split (`public/round26.js`)**: each r18-condo owns `r26-condo-teal`; blue-glass tint worked at that clone only: blue-glass 43.9 (48, 52, 55) (R47 44.9 (47, 55, 56)); other hotels unchanged. OCEAN sign keeps its own `r42-ocean-sign` material ((213, 108, 141)).
- **Tower (`public/round35.js` BAYT, `public/round32.js` spots[2])**: facade bays raised, pier strips lowered, tower palm at x 204.8 z 29.6 h 10.0 lean 0.14 tint [0.50,0.45,0.40]: tower region 33.6 (R47 34.5); grid 11/24.
- **Not done**: tower grid 24/24 (11/24); high tier <= 560 (actor atlas merge rendered black blobs, reverted; draws 563/585/579); blue-glass 42.9 and OCEAN 61.6 (actor-less bests, struck off; all-bodies lines 44.55 / 62.38 met); 640 ref_d 60.852 vs 60.837 (+0.015) and 640 ref_a 70.860 vs 70.859 (+0.001).

## Numbers (deterministic harness, 3 reps, 24 frames new from final code; 640 / 1280)

| res | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|
| 640 | 70.860 | **40.173** | 48.569 | 60.852 |
| 1280 | 72.450 | **41.103** | 49.209 | 62.727 |

Lines: 640 ref_b 40.322, ref_c 48.711, ref_d 60.837, ref_a 70.859; 1280 ref_b 41.284, ref_c 49.354, ref_d 62.730, ref_a 72.457. Spread: 640 ref_a 0.000; 640 ref_b 0.021; 640 ref_c 0.000; 640 ref_d 0.000; 1280 ref_a 0.000; 1280 ref_b 0.030; 1280 ref_c 0.000; 1280 ref_d 0.000.

Draw calls (run 1 of 3): low 298/514, medium 414/631, high 563/590, ultra 572/914. High-tier target 560: MISSED.

## Proof

- [shots/r48-EVIDENCE.md](shots/r48-EVIDENCE.md); full edition [shots/r48/EVIDENCE.md](shots/r48/EVIDENCE.md); frames shots/r48/frames (24); crops shots/r48/crops; parallax shots/r48/par; atlas attempt shots/r48/atlas; lines shots/r48/REGION_LINES.md.

## Earlier releases

- v3.27.0 Update 48: weather state per preset with real cloud geometry, all eight pairs at or below their lines - [shots/r47-EVIDENCE.md](shots/r47-EVIDENCE.md)
- v3.26.0 Update 47: blue-glass tower back to teal glass at night, real-world clouds with parallax, honest numbers with every actor visible - [shots/r46-EVIDENCE.md](shots/r46-EVIDENCE.md)
- v3.25.0 Update 46: band actors back, sphere-puff clouds, OCEAN sign and plate colour - [shots/r45-EVIDENCE.md](shots/r45-EVIDENCE.md)
- v3.24.0 Update 45: band cast and lights, tower stone/light pass, plate, ref_c/ref_d content - [shots/r44-EVIDENCE.md](shots/r44-EVIDENCE.md)
- v3.23.0 Update 44: merged road light, real kerb lamp, glyph tone path, real tower face, plate, band look-first - [shots/r43-EVIDENCE.md](shots/r43-EVIDENCE.md)
- v3.22.0 Update 43: hero car, cruiser light bar, OCEAN VIEW wall sign, tower/sign, road - [shots/r42-EVIDENCE.md](shots/r42-EVIDENCE.md)
- v3.21.0 Update 42: baseline restored, then road, band, tower, signs, car - [shots/r41-EVIDENCE.md](shots/r41-EVIDENCE.md)
- v3.20.0 Update 41 and earlier: see the releases page.
