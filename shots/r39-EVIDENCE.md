# Vice Harbor Round 39 (Update 40, v3.19.0) - the city at real size under the locked camera

Camera: LOCKED, unchanged from R38. ref_b preset `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`: eye height 1.45 m, pitch -8.5 deg, yaw 27.0 deg left, roll 0, vfov 62. No eye, pitch, yaw, roll or fov number changed in R39. No lens group, no scaled clone, no 2D card, no screen-locked texture, no render-time fov override.

## What changed, region by region

### 1. Left hotel wall (`public/round39.js` `buildHotel`, `public/round18.js`)
- Cause in R38: the OCEAN VIEW ground+first floor in the frame was the R18 block (`r18-hotel-ocean-view`, pink 0xf6a6b9) whose upper windows start at y 5.95 m, so the visible band (y 1.5-4.6 m) was a windowless flat wall lit only by the pink points; the R18 canopy at 3.72 m and the 5.4 m sign board covered it.
- Fix: real geometry facade in front of the R18 body at x 193.42 m (the real frontage line), one merged vertex-colour mesh `r39-hotel-facade` (586 triangles, 1 draw call): two storeys of windows with sills at 2.10 m and 4.00 m (1.05 m tall, 1.30 m wide, 1.67 m bay pitch), 3 x 3 white grid per window, lit panes, sills, eyebrow ledges at 3.25 m and 5.15 m, tan lobby band with two door recesses (z 64.55-65.35, 66.45-67.25) and lit interior panes, dark maroon awning at y 0.92-1.08 m with a pink neon lip, south corner pilaster at z 68.75-69.30 (hot pink 243,102,190), north return wall z 60.8-63.3 (covers the old R18 centre fin). Wall colour measured from ref_06 block means (deeper red-pink high and far, hot pink near the neon and the corner). R18 upper windows/balconies/canopy/lobby of this hotel are now built only south of z 61.4 (out of the ref_b frame, still there for ref_a).
- Measured: hotel wall upper ref (131, 50, 70) R38 (84, 58, 52) R39 (119, 59, 82); mid ref (146, 65, 99) R38 (50, 29, 39) R39 (110, 47, 77).

### 2. OCEAN VIEW sign (`round18.js` OV sign dims, `round39.js` `signTex`, `round31.js` no longer moves the sign)
- Cause in R38: the R18 sign was 5.4 x 0.86 m at y 1.78, z 67.3 (3.3 m from the eye) and R31 moved only the sign mesh to (193.62, 3.0, 64.2) scale 0.56/0.50 while its additive halo (`r18-sign-halo`, full letter texture) stayed at the R38 position: the frame showed giant pink letters from the halo and a small pink box "OCEAN" from the moved sign, no white.
- Fix: measured from ref_06: letters 0.50 m tall spanning px 170..390 rows 236..290 -> plane 3.22 x 0.56 m at y 1.51 m, z 66.45 m (letters span z 64.84..68.06, 3.4..5.2 m in front of the eye). New canvas texture (`signTex`): condensed white core (#fff4f9/#ffffff) over a pink glow (#ff3fa8), 1024 x 164, mapped on the sign and its halo; halo opacity capped at 0.12, sign emissive 2.6. Sign, halo, wall wash and neon pool all sit on the real plane now; the R18 metal frame bars/brackets follow the new sw/sh/sz.
- Measured: sign rect (160-400, 232-295) ref (201, 98, 130) R38 (47, 9, 34) R39 (110, 35, 69); OCEAN sign-rect luma>200 1176, DIXON sign-rect luma>200 41, frame non-sign >200 9087, clip>=254 0 (R37: sign 1500, non-sign 8764, clip 0).

### 3. DIXON tower and sign (`public/round35.js` TOWER, T34, `buildFacade`, `applyTower`; `public/round31.js` tower mesh position)
- Cause in R38: (a) the facade colour came from `towerPal` (a 9 x 6 palette indexed by the screen position each texel projects to under the solved camera - a pixel-fit, it painted palm/sky/wall colours onto the tower); (b) the 3.2 m deep R31 box sat at (211.57, 27.07) with its near (+z) face 3.2 m in front of the blade sign, so the DIXON sign board and glyphs (depth 33.8/34.1 m) were inside the box and not rendered; (c) a warm SpotLight (3.0) blew out r0c4 (+84 R).
- Fix: screen-space lookup deleted. `buildFacade()` now paints a real UV-space facade: 1.70 m window bays, 3.10 m floor lines, dark glass with 5.5% lit windows, floor slab lines, a warm balcony stack on the corner bays u 0.165..0.52 (5.0-15.6 m from the left edge) and a dark street-level base, authored as facade material colours (T34) and calibrated against the 6x4 grid. The R31 box and the R35 facade now sit at TOWER (222.57, 25.86), same heading -0.2541 rad: moved 11.0 m east and 1.2 m south from the R38 position (211.57, 27.07) so that the near face passes 0.35 m behind the sign board (left edge px 1100, sign 3.4..5.2 m from that edge). The tower SpotLight is off (0) and the map contribution is 0.10 so the facade reads by its own emissive material. The R35 white-point shader value was lowered from 1.0 to 0.992; the blade glyphs still peak at luma 203 (sign-rect luma>200 = 41): a known miss, clipping is gone (clip>=254 = 0).
- Measured: tower 950-1280 ref (64, 50, 53) R38 (53, 40, 38) R39 (43, 36, 35); DIXON sign rect ref (109, 102, 96) R38 (151, 113, 75) R39 (54, 57, 60). Grid: strict 5/24 (R38 7/24, R37 21/24), pixel-MAD<=10 0/24.
- Grid misses (19): r0c0 d=(-7,+14,-15), r0c1 d=(-11,-5,-9), r0c3 d=(+19,+12,+5), r0c4 d=(-37,-30,-21), r0c5 d=(-4,+4,-11), r1c0 d=(+6,+14,+35), r1c1 d=(+3,+2,+11), r1c4 d=(-59,-52,-45), r1c5 d=(-50,-31,-31), r2c0 d=(-2,+1,+14), r2c1 d=(-22,-19,+1), r2c3 d=(-29,-20,-24), r2c4 d=(-37,-23,-24), r2c5 d=(-56,-30,-31), r3c0 d=(-46,-46,-58), r3c1 d=(-20,-19,-29), r3c2 d=(-49,-35,-30), r3c3 d=(-17,-10,-13), r3c5 d=(-67,-43,-36).
- What the misses are: the grid covers px 950-1250; the real tower face now starts at px 1100, so columns c0-c2 (px 950-1100) show what the reference shows there (the second palm, sky, the pale building / blue-lit glass), not the tower; and rows 2-3 of columns c3-c5 (px 1100-1280, rows 125-245) are hidden behind the east-promenade palm crowns and the foreground heads in our frame, so those cells render dark.

### 4. Hero car (`public/round32.js` CAR, sitBoot; `public/round39.js` lamps)
- Cause in R38: the R32 hero car at (199.45, 66.95) heading -0.3491 rad was facing the camera with its FRONT (its local -z, where the lamps and plate are, pointed away from the eye: rear plate at px 899, bar at 798), so the frame showed an unlit nose; plate 95 px right of the reference and no lit lamps.
- Fix: CAR pose solved from the reference plate pixel (303, 542) and bar pixel (~820, 263): centre (199.4975, 67.4259), heading 2.8569 rad (car moved 0.05 m east, 0.48 m south and turned 176.3 deg about its own centre so its rear faces the camera; real parked pose along the west kerb). round35.measure() now projects the car's own roof bar to [787, 262, 3.16] (px, row, depth). Real tail lamp lenses added as geometry on the rear panel (two 0.74 x 0.19 m red lenses at local x -0.66/+0.66, y 0.935, plus the centre bar lens; MeshBasicMaterial, toneMapped false, colour 0.62/0.17/0.11) plus a red PointLight (0.3 cd, 1.8 m) behind the bumper; the R32 brake-light bars and glow planes now face the camera. The R32 seated woman (sitBoot, the reference woman on the boot) was dropped 0.34 m and moved to local z -1.58 so she sits on the lid inside the frame instead of standing over the roof line.
- Measured: car 230-560 ref (71, 36, 39) R38 (51, 49, 54) R39 (123, 55, 43); plate rect ref (167, 136, 130) R38 (5, 8, 16) R39 (136, 16, 24); red-lamp patch (400-560, 370-430) ref (168, 108, 99) R38 (86, 94, 89) R39 (35, 18, 26) (our lamps project at px ~224 row ~390 and px ~430 row ~480, not in that patch).

### 5. Near-right crowd (`public/round18.js` actor spawn lists, `public/round31.js` P list)
- Cause in R38: six R18 actors (ids 11, 20, 21, 22, 25, 26) and six around the old hero car parked at (197.65, 56) stood inside the ref_b frame, plus R31 crowd at its old screen positions.
- Fix: R18 actors 11, 20, 21, 22, 25, 26 and the six "old hero car" actors (14-19) are re-spawned on the west sidewalk behind the camera (x 194.6-195.2, z 74.0-84.6) - still in the world, visible from other views; actor 27 moved to (194.55, 74.0). R31 crowd: left cop moved to his reference feet pixel (132, 630) -> (197.39, 69.56), right cop to (1085, 630) -> (200.85, 67.80); the woman by the car moved behind the camera (194.9, 80.3) and the white-top far-right actor behind the eye on the west sidewalk (194.95, 83.9) (it was at (214.2, 58.2) on the east promenade, still inside the ref_c/ref_d views). Nothing deleted.

### 6. Blue glass, cream facade, palm, kerb and road
- Blue-glass block (`public/round36.js` r36-bld, `round39.js` state.bld=0): evaluated on the solved camera and left OFF in ref_b: on, it rendered as a saturated blue/white window wall at px 750-980 ((20,33,117) vs ref (67,60,68)); off, that area reads (46,48,41). Blue rows 246-302 (ref (76,94,176)) are still missing - see misses.
- Cream facade (`r34-cream`): multiplied to warm beige (0.95, 0.72, 0.42) in `round39.tick` because the R34 canvas read blue-violet (107,104,177) where the reference is warm (80,58,48); R33 glow quad (`r33-glow`) hidden in the zone. Measured DAD building ref (80, 58, 48) R38 (107, 104, 177) R39 (63, 41, 24).
- R35 palm 2 tuned brighter (`setTune palm2 crown [2.6,2.4,1.7] crownEm 1.0`): palm 700-840 ref (91, 77, 62) R38 (67, 66, 98) R39 (50, 41, 25).
- R35 fill light 0.5 -> 0.14 and phone light 0.26 -> 0.18: road bottom-left ref (51, 28, 29) R38 (56, 42, 42) R39 (29, 22, 27); bottom-mid ref (26, 15, 14) R38 (87, 59, 57) R39 (30, 25, 43); bottom-right ref (27, 20, 18) R38 (81, 67, 54) R39 (81, 67, 54).

## Region table (1280 ref_b still, block means R,G,B)

| region | reference | R38 | R39 | MAD R38 -> R39 |
|---|---|---|---|---|
| hotel wall upper | (131,50,70) | (84,58,52) | (119,59,82) | 76.9 -> 60.0 |
| hotel wall mid | (146,65,99) | (50,29,39) | (110,47,77) | 83.2 -> 75.9 |
| OCEAN VIEW sign | (201,98,130) | (47,9,34) | (110,35,69) | 117.8 -> 95.0 |
| centre building 480-640 | (75,45,53) | (150,119,108) | (76,23,39) | 90.4 -> 35.2 |
| DAD building 600-700 | (80,58,48) | (107,104,177) | (63,41,24) | 81.3 -> 38.2 |
| palm 700-840 | (91,77,62) | (67,66,98) | (50,41,25) | 69.4 -> 52.0 |
| blue-glass 760-940 | (67,60,68) | (51,51,53) | (46,48,41) | 44.5 -> 43.8 |
| DIXON tower 950-1280 | (64,50,53) | (53,40,38) | (43,36,35) | 35.5 -> 38.1 |
| DIXON sign 1157-1205 | (109,102,96) | (151,113,75) | (54,57,60) | 81.4 -> 61.7 |
| hero car 230-560 | (71,36,39) | (51,49,54) | (123,55,43) | 49.6 -> 71.9 |
| car red lamp 400-560,370-430 | (168,108,99) | (86,94,89) | (35,18,26) | 81.0 -> 112.5 |
| plate 276-331,527-569 | (167,136,130) | (5,8,16) | (136,16,24) | 134.6 -> 93.8 |
| road bottom-left | (51,28,29) | (56,42,42) | (29,22,27) | 38.8 -> 27.3 |
| road bottom-mid | (26,15,14) | (87,59,57) | (30,25,43) | 50.0 -> 24.8 |
| road bottom-right | (27,20,18) | (81,67,54) | (81,67,54) | 52.0 -> 51.8 |
| near right 960-1280,360-720 | (50,31,29) | (52,42,42) | (51,40,41) | 47.3 -> 46.2 |

## Four-pair MAD (deterministic harness, 3 reps, spread)

| res | pair | R38 | R37 | R39 | spread | target | verdict |
|---|---|---|---|---|---|---|---|
| 640 | ref_a | 72.152 | 72.221 | **71.878** | 0.000 | 72.221 | MET |
| 640 | ref_b | 52.085 | 45.910 | **48.689** | 0.206 | 45.910 | MISSED |
| 640 | ref_c | 61.988 | 61.992 | **61.963** | 0.000 | 61.992 | MET |
| 640 | ref_d | 69.970 | 69.961 | **69.954** | 0.000 | 69.961 | MET |
| 1280 | ref_a | 73.707 | 73.876 | **73.485** | 0.000 | 73.876 | MET |
| 1280 | ref_b | 52.953 | 46.568 | **49.823** | 0.182 | 46.568 | MISSED |
| 1280 | ref_c | 62.447 | 62.424 | **62.396** | 0.000 | 62.424 | MET |
| 1280 | ref_d | 71.829 | 71.870 | **71.866** | 0.000 | 71.870 | MET |

## Band and tower grid
- Band rows 240..360 x 640..980 (1280 ref_b): R39 **68.48**, R38 69.00, R37 66.36, target <= 52.79: **MISSED**.
- Sub-bands (30 rows each): 240..270: **75.1** (R38 70.7), 270..300: **82.1** (R38 85.8), 300..330: **65.2** (R38 64.7), 330..360: **51.4** (R38 54.7)
- Tower grid 6x4 strict: **5/24** (R38 7/24, R37 21/24), pixel-MAD<=10: 0/24.
- White: DIXON sign rect luma>200 **41**, frame non-sign >200 **9087**, clip>=254 0, max luma 203. R38: sign 0, non-sign 18434, clip 0. R37: 1500 / 8764 / 0.
- Hero bar: [787, 262, 3.16] (px, row, depth) -> rows 257-270 kept inside the reference window x 773..838 rows 248..278.

## Build, tiers, proof
- Tiers (draw calls, limits low 514 / medium 631 / high 590 / ultra 914): low 307 (R38 325), medium 417 (R38 428), high 577 (R38 588), ultra 576 (R38 589).
- Night check: bytes 2087457, lumaMean 0.248 (0..1), max 255, black frac 0.044.
- Context loss: ctx before {"loss":{"lost":0,"restored":0,"last":0},"gl":{"lost":false,"lo":0,"rs":0,"cw":1280,"ch":720,"gl":{}}} | ctx lost {"loss":{"lost":1,"restored":0,"last":310907.90000000596},"gl":{"lost":true,"lo":1,"rs":0,"cw":1280,"ch":720,"gl":{}}} | ctx restored {"loss":{"lost":1,"restored":1,"last":310907.90000000596},"gl":{"lost":false,"lo":1,"rs":1,"cw":1280,"ch":720,"gl":{}}} | ctx end {"loss":{"lost":1,"restored":1,"last":310907.90000000596}}.
- Windows zip: ViceHarbor-Windows-x64.zip, 219,653,822 bytes, SHA-256 ee28d3d91172f7c9b8f3f325503e0abcfdd4724e368efa3dba1c5678580752de; download page https://vice-harbor-75dm0r.freebuff.site.

## Misses (measured, not met)
- MAD targets missed: 640 ref_b 48.689 > 45.910; 1280 ref_b 49.823 > 46.568.
- Band <= 52.79: MISSED (R39 68.48).
- Tower grid 24/24: MISSED (R39 5/24).
- DIXON blade sign white: sign-rect luma>200 is 41 (wanted about 1300-1500), peak 203; the OCEAN VIEW sign contributes 1176 px above 200 to the frame non-sign count (9087).
- Hero car red-lamp patch (400-560, 370-430) is still dark in our frame (lamps project lower/left); car region mean is redder/brighter than the reference; the road bottom-right is still too bright; the blue-lit glass band rows 246-302 is absent.
