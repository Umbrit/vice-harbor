# Round 52 / Update 53 (v3.32.0) - evidence (compact; full: shots/r52/EVIDENCE.md)

Camera locked (`lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`); no card, no lookup, no gate, no body or light hidden. R49 lines untouched.

## Step 1, hero-car light state (shipped, fixed at the source)
- Cause: `public/round39.js` tail lamp planes take `fl = 0.92 + 0.08 * Math.sin(performance.now() * 0.0021)` (wall-clock sine). At-capture diff showed only the 3 lamp colours change.
- Fix: `const fl = 0.84;`.
- Before 7 frames: hero MAD 40.08 / 40.20 / 40.19 / 39.99 / 40.33 / 40.01 / 40.19 -> spread 0.344.
- After 3 fresh processes: hero MAD 39.98 / 39.98 / 39.98 -> spread **0.007** (<= 0.05 MET). Lamp quad means (78,43,41) / (61,25,26) / (53,21,23), lamp mean (169,106,90) identical on all 3.

## Step 2, high tier and the draws that are really there
- High calls, 3 fresh runs: **555 / 545 / 572** (target 560: 2 of 3; R51 583 / 576 / 608).
- Census at [8.35,2.58,17.98] (`shots/r52/census.json`): 308 in-frustum meshes, 308 calls, 706,959 tris, 219 materials. Top groups: 39 traffic bodies (39 calls, 150,512 tris), 34 unnamed scene meshes (88,784 tris), 9 ped-lod, 8 vh-lamp, 4 vh-body-full, 4 r16-dice, 3 vh-trim, and 11 full GLB rigs (8-10 skinned prims each = 104 draws): player avatar + 10 R6/R7 static NPC rigs added with `scene.add(ctl.root)` at 38-358 m, no LOD.
- Kept: `public/round19.js` LOD rig-part leak fix (rig loose meshes + face-kit follow the LOD); 308 -> 305 in-frustum meshes (3 face-kit draws gone). Probe-only: `round32.js` census()/census2().
- Not merged: the 10 NPC rigs (~95 calls) - needs its own build and crop proof; left for R53.

## Step 3, OCEAN sign red (left)
- Cover 9/9 pixels `r42-ocean-sign`: MeshBasicMaterial, canvas 1024x240 map, no emissive/lights, toneMapped=false; face #d03656, glow #ff7fae / #ffb4cc / #ffe6ef.
- Levers: base (213,108,141) MAD 62.38; face #c03656 -> (215,106,141) 62.97; signK red 0.5 -> (208,102,143) 65.19; state.sign x0.85 -> (216,99,130) 64.18; R51 signK g/b -> (216,98,130) 64.29.
- Red floor is downstream of the material: finish pass (round21.js S-curve 0.22, sat 1.05, shoulder 0.80, vite 0.34) + bloom (0.86 / 0.42) lift R and push G/B down; G 98 and B 130 only come with R 216; every lever raises MAD. Not changed.

## Step 4, blue-glass re-pointed
- Old (67,60,68) box 760,0-940,240: **covered, not measurable** (palm2 crown/trunk, r33 trunks, r18-wire, actor Head, far tower); kept in the region table.
- New box **870,130,915,180**: ref mean (61,60,83), ren (37,47,71), MAD 33.3. Centre (892,155) raycast -> `r18-condo` / `r26-condo-teal`, MeshStandardMaterial, #9b93be, d 89.6 m.
- Lever x(3.2,1.75,1.40) on 4 `r26-condo-teal` materials: win box (37,47,71) -> (51,55,77), MAD 33.25 -> 33.34; box 860-920,120-190 MAD 34.69 -> 34.42; box 880-920,110-170 29.15 -> 29.09; covered old box 43.85 -> 44.88; gates unchanged; whole-frame 41.0911 -> 41.1394. Not kept.

## Step 5, tower grid (bay + crown rows 0-2; row 3 excluded)
- Row 3 cover: actors Casual_Woman_5, Casual_Man_5, Casual_Man_1, vh-body-full, Business_Woman_4, Business_Woman_5 (2.3-3.0 m, plus one car at 17.7 m).
- Strict 24: **11/24**. Rows 0-2 (18 cells): **10/18**.
- Levers: stone (1.35,1.20,1.05) -> tower 34.97, 9/24, rows 8/18 (3 gains / 5 losses); key 520 -> no effect; lamp 4.0 -> tower 33.69, 0 gains. None kept. Gates stay band 50.57, blue rows 57.5, tower 33.60.

## Pairs and regions (24 new frames, 3 reps; final code)
| res | pair | R52 | R49 line | delta |
|---|---|---|---|---|
| 640 | ref_a | 70.865 | 70.853 | +0.012 |
| 640 | ref_b | 40.149 | 40.152 | -0.003 |
| 640 | ref_c | 48.565 | 48.566 | -0.001 |
| 640 | ref_d | 60.852 | 60.851 | +0.001 |
| 1280 | ref_a | 72.453 | 72.458 | -0.005 |
| 1280 | ref_b | 41.092 | 41.104 | -0.012 |
| 1280 | ref_c | 49.206 | 49.202 | +0.004 |
| 1280 | ref_d | 62.725 | 62.726 | -0.001 |

All pairs within 0.02 of R49. Band 50.57; rows 59.7 / 57.1 / 44.3 / 41.2; blue rows 57.5; tower 33.60; hero car 40.00; OCEAN 62.40; plate 79.2; DAD 41.7; near right 29.5; grid 11/24.

## Ship
- Zip 219,680,426 bytes, sha256 ee8a4b3d1fadb1d771687dd26eff0a3f0085c434f48a9fb5b5c930f1a403a7c8. APP_VERSION 3.32.0. Release v3.32.0. Download page Update 53.
- Shipped: round39.js lamp flicker fix; round19.js LOD rig-part leak fix; round32.js census readers.
- Probed and reverted/not kept: OCEAN sign levers, tower cell levers, blue-glass lever; NPC merge not attempted.
- Left: high tier <= 560 (2 of 3); NPC rig merge; OCEAN (201,98,130); grid strict 11/24, rows 0-2 10/18; blue-glass (67,60,68) covered.
