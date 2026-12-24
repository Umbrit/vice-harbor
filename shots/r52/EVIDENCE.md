# Round 52 / Update 53 (v3.32.0) - evidence

Round 52 works in the order given: (1) kill the hero-car light flip at the source and prove it in three fresh processes; (2) census of the draws that are really there at the gameplay camera [8.35, 2.58, 17.98] on the high tier, then a source fix of what the census shows; (3) OCEAN sign red channel; (4) blue-glass line re-pointed at glass that is really drawn; (5) tower grid bay and crown cells. ref_b camera locked (`lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`); no 2D card, no scaling to fit a picture, no screen-locked lookup, no camera-eye gate, no body or light hidden to buy a number.

## 1. Step 1 - hero-car light state (shipped, fixed at the source)

- **Cause:** the three `r39-taillamp` / `r39-taillamp-c` planes (children of `r32-hero-car`) take their material colour from a wall-clock sine in `public/round39.js`: `const fl = 0.92 + 0.08 * Math.sin(performance.now() * 0.0021);`. The at-capture state diff (`build/research/sc_r52_flip3.cjs`, `build/logs/r52flip3.out`) showed ONLY those three lamp colours differ between frames (e.g. #683430 at fl 0.99 vs #64322e at fl 0.914); lights, sprites, env.night and post were identical.
- **Fix:** `public/round39.js` now `const fl = 0.84;` (the low end of the old flicker range, the state R49 line 39.99 was read in). No other change.
- **Proof (same camera, 3 fresh frames in 3 fresh processes, `build/research/r52_proof.sh` -> `shots/r52/flip/r52fix{1,2,3}.png`):**

| set | frame | hero MAD | lamp box MAD | lamp mean | quad means (R,G,B) |
|---|---|---|---|---|---|
| before | r52fl2_1.png | 40.08 | 84.21 | (169,106,90) | (79,43,41) / (62,25,26) / (54,21,23) |
| before | r52fl2_2.png | 40.20 | 84.21 | (169,106,90) | (80,43,41) / (64,26,26) / (56,21,23) |
| before | r52fl2_3.png | 40.19 | 84.21 | (169,106,90) | (80,43,41) / (63,25,26) / (55,21,23) |
| before | r52flip1.png | 39.99 | 84.21 | (169,106,90) | (78,43,41) / (61,25,26) / (53,21,23) |
| before | r52flip2.png | 40.33 | 84.21 | (169,106,90) | (81,44,42) / (65,26,27) / (57,22,23) |
| before | r52flip3.png | 40.01 | 84.21 | (169,106,90) | (78,43,41) / (62,25,26) / (53,21,23) |
| before | r52flip4.png | 40.19 | 84.21 | (169,106,90) | (80,43,41) / (63,25,26) / (55,21,23) |
| after | r52fix1.png | 39.98 | 84.21 | (169,106,90) | (78,43,41) / (61,25,26) / (53,21,23) |
| after | r52fix2.png | 39.98 | 84.19 | (169,106,90) | (78,43,41) / (61,25,26) / (53,21,23) |
| after | r52fix3.png | 39.98 | 84.14 | (169,106,90) | (78,43,41) / (61,25,26) / (53,21,23) |

- **Before spread:** hero MAD [40.08, 40.204, 40.192, 39.989, 40.333, 40.013, 40.192] over 7 frames (min 39.99, max 40.33) -> spread **0.344**.
- **After spread (3 fresh processes):** hero MAD [39.984, 39.985, 39.978] -> spread **0.007** (<= 0.05 MET). Car light pixel means identical to the nearest level: lamp mean (169,106,90), quad means (78,43,41), (61,25,26), (53,21,23) on all three frames.
- Residual between fresh processes: sparse AA/TAA edge noise on the whole frame (mean 0.23); the lamp quads themselves are identical (quad means equal, pixel mean difference 0.00 on the quads).

## 2. Step 2 - high tier and the draws that are really there

- **High tier, three fresh runs (`build/logs/r52tiers1..3.out`):** calls **555 / 545 / 572** (target 560; R51 583 / 576 / 608).
  - r52tiers1.out: {"low": 295, "medium": 411, "high": 555, "ultra": 576}
  - r52tiers2.out: {"low": 292, "medium": 397, "high": 545, "ultra": 554}
  - r52tiers3.out: {"low": 315, "medium": 411, "high": 572, "ultra": 584}
- **Census at the gameplay camera (high tier, ship levers, `build/research/sc_r52_census2.cjs` -> `build/logs/r52census2.out`, JSON `shots/r52/census.json`):** camera [8.35, 2.58, 17.98]; **308 in-frustum meshes, 308 calls, 706959 tris, 219 distinct material instances** (instances 36, sprites 0). Top draw groups by call count (group key = top-level chain | mesh name, material, mesh count, triangles, calls):

| # | object (top chain \| mesh) | material | meshes | tris | calls |
|---|---|---|---|---|---|
| 1 | `(Group) | (noname)` | (noname)/MeshPhysicalMaterial | 39 | 150,512 | 39 |
| 2 | `(Mesh) | (noname)` | (noname)/MeshStandardMaterial | 34 | 88,784 | 34 |
| 3 | `(Group) | ped-lod` | (noname)/MeshStandardMaterial | 9 | 14,220 | 9 |
| 4 | `(Group) | vh-lamp` | (noname)/MeshBasicMaterial | 8 | 32 | 8 |
| 5 | `(Group) | vh-body-full` | (noname)/MeshPhysicalMaterial | 4 | 78,498 | 4 |
| 6 | `r16-dice | (noname)` | (noname)/MeshStandardMaterial | 4 | 48 | 4 |
| 7 | `(Group) | Casual_Man_1` | Skin_3/MeshStandardMaterial | 3 | 7,248 | 3 |
| 8 | `(Group) | Casual_Man_2` | Face_Casual_Man/MeshStandardMaterial | 3 | 9,216 | 3 |
| 9 | `(Group) | Casual_Man_3` | Hair_Black/MeshStandardMaterial | 3 | 4,032 | 3 |
| 10 | `(Group) | Casual_Man_4` | Denim/MeshStandardMaterial | 3 | 9,540 | 3 |
| 11 | `(Group) | Casual_Man_5` | Tee_Navy/MeshStandardMaterial | 3 | 7,596 | 3 |
| 12 | `(Group) | Casual_Man_6` | Sneaker_White/MeshStandardMaterial | 3 | 2,304 | 3 |
| 13 | `(Group) | Casual_Man_7` | Sole_White/MeshStandardMaterial | 3 | 648 | 3 |
| 14 | `(Group) | Casual_Man_8` | Steel/MeshStandardMaterial | 3 | 216 | 3 |
| 15 | `(Group) | Casual_Man_9` | Strap_Black/MeshStandardMaterial | 3 | 648 | 3 |
| 16 | `(Group) | face-kit` | (noname)/MeshStandardMaterial | 3 | 3,734 | 3 |
| 17 | `(Group) | r19-close-ped` | (noname)/MeshStandardMaterial | 3 | 11,444 | 3 |
| 18 | `(Group) | Construction_Worker_1` | Skin_4/MeshStandardMaterial | 3 | 4,896 | 3 |
| 19 | `(Group) | Construction_Worker_2` | Face_Worker/MeshStandardMaterial | 3 | 9,216 | 3 |
| 20 | `(Group) | Construction_Worker_3` | Hair_Black/MeshStandardMaterial | 3 | 4,032 | 3 |

Material-instance groups (one shared material = one merge candidate; `shots/r52/census.json` -> mats) are listed in the JSON; the 39 traffic bodies share `vh-body-full`-style unnamed Physical materials in 2-call groups (one material per car pair), the city crowd rigs share the GLB materials (Hair_Black, Denim, Face_Casual_Man, ...), and the rest is per-object.

- **What the census shows:** the draws are not the R19 close-ped rigs, the face-kit or the 9-part rigs (R51). They are: 39 traffic bodies (39 calls, 150,512 tris; one unnamed MeshPhysicalMaterial per car body + 4 `vh-body-full`), 34 unnamed top-level scene meshes (88,784 tris), 9 `ped-lod` impostors, 8 `vh-lamp`, 4 `r16-dice`, 3 `vh-trim`, and **eleven full GLB rigs (8-10 SkinnedMesh primitives each) = 104 draws**: the player avatar at [7.5, 0.1, 12] (9 draws) and 10 static NPC rigs added with `scene.add(ctl.root)` by the R6 docks `makeWorker` (`public/game.js:6068`) and the R7 far-side `makePed` (`public/game.js:6139`): [232.5,0,28], [87.5,0,104], [358,0,104], [9.6,0,65.2], [50.6,0,-21.5], [-48,0,-46], [-46,0,-47], [171,0,55.8], [217,0,13] and one at the origin (diagnostic `rigs` in `build/logs/r52verify.out`). They have no group wrapper, no LOD and no distance cull, so they are drawn at 38-358 m in the gameplay frustum (`Casual_Man_1..9`, `Construction_Worker_1..10`, `Business_Woman_1..`, `Business_Man_1..` rows in the table above).
- **Source fix kept (LOD rig-part leak, `public/round19.js`):** `rigState`/`applyMode` hid only the `SkinnedMesh` list when an R18/R31/city actor went to `close`, `imp` or `none` mode; the rig's plain meshes and the `face-kit` attached on the Head bone stayed visible. Now every rig mesh follows the LOD. Measured with the same census at the gameplay camera (`build/logs/r52verify.out` v1 head): in-frustum meshes 308 -> 305, i.e. the 3 leaked `face-kit` draws are gone (tris 706,959 -> 659,417 includes traffic that left the frustum in the second run). This is a real 3-call gain at the gameplay camera, not the big one.
- **Not merged this round:** the 10 R6/R7 NPC rigs (~95 calls) are the real spender at this camera. A one-atlas SkinnedMesh merge (or the city impostor LOD) for them was NOT attempted: it needs its own build, in-shot mesh count, merged tris and a 1:1 crop MAD <= 0.5 proof, and the round ran out of time with the det chain. Left for R53. R19 close-ped batch, face-kit and 9-part rigs: unchanged (default OFF, `localStorage.r51_cb`).

## 3. Step 3 - OCEAN sign red channel (left; reason with numbers)

- **Cover (raycast, ship state, `build/logs/r52levers.out` -> picks):** 9/9 OCEAN sample pixels hit `r42-ocean-sign` (top `r42-ocean-sign`) at 7.3-8.7 m. Material `r42-ocean-sign`: **MeshBasicMaterial**, map = 1024x240 CanvasTexture (sRGB), colour from `r39.state.sign` / `signK` (`0.95*k0, 0.88*k1, 0.87*k2`), **no emissive, no lights, toneMapped = false, fog = false, DoubleSide**. Canvas colours: face `#d03656`, glow `#ff7fae` x2 (shadowBlur 22), `#ffb4cc` (shadowBlur 10), core `#ffe6ef`.
- **Levers (1280 ref_b probe frames, `shots/r52/probes/r52l_*.png`):**

| stage | lever | OCEAN mean | OCEAN MAD | whole MAD |
|---|---|---|---|---|
| r52l_base | base | (213, 108, 141) | 62.38 | 0.0000 |
| r52l_texR | canvas face #c03656 | (215, 106, 141) | 62.97 | 0.0000 |
| r52l_ocr2 | signK red 0.5 | (208, 102, 143) | 65.19 | 0.0000 |
| r52l_dim | state.sign 0.85 (all channels x0.85) | (216, 99, 130) | 64.18 | 0.0000 |

- **What holds the red:** the red floor is downstream of the sign material. Cutting the sign red makes output red go UP (#d03656 -> #c03656: R 213 -> 215; signK red 0.5: R 213 -> 208 only while G falls 108 -> 102), and scaling all three channels x0.85 gives G 99 (target 98) and B 130 (target 130) with **R 216**. The finish pass (`public/round21.js`: luma S-curve contrast 0.22 with pivot at 0.5, saturation 1.05, shoulder 0.80, vite vignette 0.34) plus bloom (threshold 0.86, strength 0.42) lifts the hot pink sign pixels (R well above the pivot) and pushes G/B (below the pivot) down, so the material cannot lower red while green stays at 98. Every lever raises the OCEAN region MAD (base 62.38). **Left unchanged** (`signK [1,1,1]`, no source edit).

## 4. Step 4 - blue-glass re-pointed at glass that is really drawn

- **Old line (67,60,68), box 760,0-940,240 - marked covered and not measurable** (kept in the region table, not used as a target): covered by `r35-palm2` crown/trunk, `r33-palm` trunks, `r18-wire`, R35 actor Head and far `r31-tower-dixon`. Rendered mean (48, 52, 55), MAD 43.9.
- **New window box:** `870,130,915,180`, reference mean **(61, 60, 83)**, rendered mean (37, 47, 71), MAD 33.3.
- **Raycast through the centre (892,155) and (880,160), ship state:** (892,155) -> r18-condo / r26-condo-teal, MeshStandardMaterial, #9b93be, map 256x256, 89.6 m; (880,160) -> r18-condo / r26-condo-teal #9b93be, 89.3 m; (890,140) -> r18-condo / r26-condo-teal #9b93be, 89.6 m; (870,130) -> r18-condo / r26-condo-teal #9b93be, 90.2 m
- **Lever (one):** `r26-condo-teal` material colour x (3.2, 1.75, 1.40) on every `r26-condo-teal` mesh (4 materials): win box (870,130,915,180): ren (37,47,71) -> (51,55,77) vs ref (61,60,83), MAD 33.25 -> 33.34; box 860,120,920,190: (34,44,64) -> (42,49,68) vs ref (61,60,81), MAD 34.69 -> 34.42; box 880,110,920,170: MAD 29.15 -> 29.09; covered old box 760-940: MAD 43.85 -> 44.88; gates unchanged (band 50.56, blue rows 57.51, tower 33.63, OCEAN 62.38); whole-frame MAD 41.0911 -> 41.1394. Frames shots/r52/probes/r52b_base.png and r52b_blue.png (same process, same state).

- **Verdict:** the lever moves the blue-glass means about 60% of the way to the reference and lowers MAD in the two larger boxes (-0.27 and -0.06), but raises the narrow window MAD by +0.09 and the whole-frame MAD by +0.048 (palm trunks, hotel sand trim and wire stay dark inside the boxes) -> **not kept**; `r26-condo-teal` tint stays (1.55, 0.62, 0.88), source unchanged.

## 5. Step 5 - tower grid, bay and crown cells only (rows 0-2)

- **Cover of row 3 (excluded from the bay+crown grid, still counted in the strict 24):** r3c0 `Casual_Woman_5` (r35-root, Knit_Mustard, 2.3 m); r3c1 `Casual_Man_5` (r35-root, Tee_Navy, 3.0 m); r3c2 `Casual_Man_1` (r35-root, Skin_3, 2.9 m); r3c3 `vh-body-full` (vh-vehicle, 17.7 m); r3c4 `Business_Woman_4` (r32-root, Shirt_White, 2.7 m); r3c5 `Business_Woman_5` (r32-root, Suit_Navy, 2.9 m). Also in rows 0-2: r2c0 `face-kit` under Head (r35-root, 2.3 m), r2c2 `r30-face-hi` under Head (r35-root, 3.0 m), r2c5 `Casual_Man_2` (r32-root, Face_Casual_Man, 4.1 m), r2c1/r1c1/r0c0/r0c1 `r18-wire` / `r32-palm-trunks` / `r31-tower-dixon` / `r43-tower-stone-mesh` / `r35-sign-board` / `r43-tower-lit-mesh` (raycast picks, `build/logs/r52levers.out`).
- **Strict 24 cells:** **11/24**. **Bay + crown 18 cells (rows 0-2):** **10/18**.
- **Levers (one at a time, 1280 ref_b probe frames; gates band, blue rows, tower region):**

| lever | tower region | band | blue rows | strict 24 | rows 0-2 | gains / losses (rows 0-2) | verdict |
|---|---|---|---|---|---|---|---|
| base | 33.63 | 50.57 | 57.51 | 11/24 | 10/18 | - | - |
| stone().color (1.35, 1.20, 1.05) | 34.97 | 50.56 | 57.50 | 9/24 | 8/18 | 3 / 5 | not kept (tower worse, net -2) |
| key().intensity 520 | 33.63 | 50.55 | 57.49 | 11/24 | 10/18 | 0 / 0 | no effect |
| TUNE.tower.lamp 4.0 | 33.69 | 50.55 | 57.49 | 11/24 | 10/18 | 0 / 0 | not kept (tower +0.06) |

- Stone tint moved the bay cells the right way: r0c0 R -13.2 -> -8.3, r0c1 R -13.6 -> -3.7 (WIN), r1c0 R -13.8 -> -7.0 (WIN), r2c0 -24.7 -> -16.1, but the crown cells overshot (r1c1 G +12.6 -> +15.8, r1c2 G +14.6 -> +18.3, r0c3 R +5.6 -> +16.2, r0c5 R -1.6 -> +13.9, r1c5 R +1.7 -> +19.0) and the tower region went 33.63 -> 34.97: not kept. Key intensity 520 changes nothing on the pixels. Lamp 4.0 moves a few cells by <1 unit and raises the tower region. No cell lever is kept; the grid stays at the R51 pixel values (strict 11/24, rows 0-2 10/18).

| cell | ren R,G,B | ref R,G,B | chDiff R,G,B | cell MAD | verdict |
|---|---|---|---|---|---|
| r0c0 | 22.6, 27.5, 27.3 | 35.9, 30.1, 41.1 | -13.2, -2.6, -13.8 | 14.72 | LOST |
| r0c1 | 36.8, 32.2, 34.7 | 50.4, 44.0, 41.7 | -13.6, -11.9, -7.1 | 21.59 | LOST |
| r0c2 | 40.3, 34.7, 38.5 | 42.7, 32.9, 30.8 | -2.5, +1.8, +7.7 | 13.25 | WIN |
| r0c3 | 46.7, 40.5, 39.6 | 41.1, 35.4, 32.4 | +5.6, +5.0, +7.2 | 12.98 | WIN |
| r0c4 | 100.3, 96.3, 93.6 | 98.2, 91.9, 85.7 | +2.1, +4.4, +7.9 | 33.70 | WIN |
| r0c5 | 74.2, 49.1, 45.9 | 75.9, 48.6, 43.9 | -1.6, +0.4, +2.0 | 29.00 | WIN |
| r1c0 | 32.6, 31.8, 34.0 | 46.5, 39.9, 29.6 | -13.8, -8.1, +4.4 | 14.72 | LOST |
| r1c1 | 56.7, 53.6, 39.8 | 49.4, 41.0, 26.1 | +7.2, +12.6, +13.8 | 25.49 | LOST |
| r1c2 | 52.9, 52.3, 38.8 | 46.7, 37.6, 32.5 | +6.2, +14.6, +6.3 | 18.03 | LOST |
| r1c3 | 51.3, 45.9, 40.8 | 52.8, 44.7, 40.4 | -1.5, +1.2, +0.4 | 24.83 | WIN |
| r1c4 | 113.2, 108.9, 105.6 | 120.8, 114.2, 107.6 | -7.6, -5.4, -2.0 | 42.36 | WIN |
| r1c5 | 84.4, 55.9, 49.9 | 82.7, 56.2, 48.6 | +1.7, -0.3, +1.4 | 40.33 | WIN |
| r2c0 | 40.7, 37.2, 33.7 | 65.4, 57.9, 45.2 | -24.7, -20.8, -11.5 | 22.09 | LOST |
| r2c1 | 81.1, 71.4, 49.9 | 77.8, 65.7, 38.9 | +3.3, +5.7, +10.9 | 44.30 | LOST |
| r2c2 | 51.1, 42.8, 34.6 | 61.6, 50.4, 40.7 | -10.4, -7.5, -6.0 | 25.34 | LOST |
| r2c3 | 51.4, 43.9, 39.6 | 51.2, 42.7, 46.1 | +0.2, +1.3, -6.5 | 15.07 | WIN |
| r2c4 | 53.3, 41.0, 41.8 | 47.5, 35.8, 36.7 | +5.8, +5.2, +5.1 | 12.76 | WIN |
| r2c5 | 80.0, 51.4, 44.5 | 81.5, 51.1, 44.1 | -1.5, +0.3, +0.5 | 28.97 | WIN |
| r3c0 (row 3, covered) | 84.9, 71.4, 70.4 | 92.0, 78.2, 92.7 | -7.1, -6.8, -22.3 | 57.54 | LOST |
| r3c1 (row 3, covered) | 53.4, 44.8, 43.5 | 72.3, 64.6, 69.1 | -19.0, -19.8, -25.6 | 44.30 | LOST |
| r3c2 (row 3, covered) | 21.3, 24.5, 31.9 | 80.1, 65.2, 59.4 | -58.9, -40.8, -27.6 | 45.11 | LOST |
| r3c3 (row 3, covered) | 47.4, 40.5, 43.3 | 54.1, 45.9, 46.0 | -6.6, -5.4, -2.7 | 24.44 | WIN |
| r3c4 (row 3, covered) | 62.4, 46.9, 50.2 | 42.8, 30.1, 30.0 | +19.5, +16.9, +20.2 | 23.76 | LOST |
| r3c5 (row 3, covered) | 46.2, 35.1, 33.9 | 99.6, 68.6, 58.1 | -53.4, -33.5, -24.2 | 56.77 | LOST |

## 6. Pairs and regions (24 frames new from the final code, 3 reps each)

| res | pair | R52 mean | reps | spread | R51 (prev) | R49 line | verdict |
|---|---|---|---|---|---|---|---|
| 640 | ref_a | **70.865** | 70.865/70.865/70.865 | 0.0000 | 70.857 | 70.853 | over +0.012 |
| 640 | ref_b | **40.149** | 40.149/40.149/40.149 | 0.0000 | 40.169 | 40.152 | MET |
| 640 | ref_c | **48.565** | 48.565/48.565/48.565 | 0.0000 | 48.549 | 48.566 | MET |
| 640 | ref_d | **60.852** | 60.852/60.852/60.852 | 0.0000 | 60.852 | 60.851 | over +0.001 |
| 1280 | ref_a | **72.453** | 72.453/72.453/72.453 | 0.0000 | 72.455 | 72.458 | MET |
| 1280 | ref_b | **41.092** | 41.092/41.092/41.092 | 0.0000 | 41.120 | 41.104 | MET |
| 1280 | ref_c | **49.206** | 49.206/49.206/49.206 | 0.0000 | 49.211 | 49.202 | over +0.004 |
| 1280 | ref_d | **62.725** | 62.725/62.725/62.725 | 0.0000 | 62.730 | 62.726 | MET |

Band rows 240-360 x 640-980: **50.57** (R51 50.57, R49 50.54, gate 50.48). Rows 240-270 / 270-300 / 300-330 / 330-360: 59.7 / 57.1 / 44.3 / 41.2. Blue rows: 57.50. Tower region: 33.60.

| region | ref mean | R52 mean | R52 MAD | R51 MAD |
|---|---|---|---|---|
| hotel wall upper | (131, 50, 70) | (123, 52, 64) | 57.1 | 57.1 |
| hotel wall mid | (146, 65, 99) | (169, 60, 90) | 59.9 | 59.9 |
| OCEAN VIEW sign | (201, 98, 130) | (213, 108, 141) | 62.4 | 62.4 |
| centre building 480-640 | (75, 45, 53) | (76, 23, 41) | 35.9 | 35.9 |
| DAD building 600-700 | (80, 58, 48) | (54, 39, 42) | 41.7 | 41.7 |
| palm 700-840 | (91, 77, 62) | (48, 41, 33) | 51.3 | 51.3 |
| blue-glass 760-940 | (67, 60, 68) | (48, 52, 55) | 43.9 | 43.8 |
| blue-glass win 870-915,130-180 | (61, 60, 83) | (37, 47, 71) | 33.3 | 33.3 |
| blue-glass box 860-920,120-190 | (61, 60, 81) | (34, 44, 64) | 34.7 | 34.7 |
| blue rows246-302 | (105, 96, 146) | (109, 86, 124) | 57.5 | 57.5 |
| DIXON tower 950-1280 | (64, 50, 53) | (52, 43, 48) | 33.6 | 33.6 |
| DIXON sign 1157-1205 | (109, 102, 96) | (111, 105, 101) | 39.5 | 39.5 |
| hero car 230-560 | (71, 36, 39) | (68, 40, 38) | 40.0 | 40.4 |
| car red lamp 400-560,370-430 | (168, 108, 99) | (169, 106, 90) | 84.2 | 84.2 |
| plate 276-331,527-569 | (167, 136, 130) | (160, 144, 129) | 79.2 | 79.2 |
| road bottom-left | (51, 28, 29) | (49, 28, 28) | 24.9 | 24.9 |
| road bottom-mid | (26, 15, 14) | (32, 20, 22) | 19.1 | 19.1 |
| road bottom-right | (27, 20, 18) | (21, 12, 25) | 14.5 | 14.5 |
| near right 960-1280,360-720 | (50, 31, 29) | (17, 12, 25) | 29.5 | 29.5 |

## 7. Shipped / probed and reverted / left

- **Shipped:** `public/round39.js` hero-car tail lamp flicker fixed at the source (`const fl = 0.84;`); `public/round19.js` LOD rig-part leak fix (rig loose meshes + face-kit follow the LOD; 308 -> 305 in-frustum meshes at the gameplay camera); `public/round32.js` `census()`/`census2()` debug readers (probe only, no render change). `APP_VERSION` 3.32.0.
- **Probed and reverted / not kept:** OCEAN sign levers (face red, signK red, state.sign 0.85, R51 signK green/blue) - red floor downstream of the material; tower cells levers (stone tint, key 520, lamp 4.0) - none keeps the gates and gains cells; blue-glass lever (see above); high-tier NPC-rig merge not attempted.
- **Left:** high tier <= 560 in three runs (555 / 545 / 572: two of three); the 10 R6/R7 NPC rigs (~95 calls at the gameplay camera) unmerged; R19 close-ped batch / face-kit / 9-part rigs still default OFF; OCEAN (201,98,130); tower grid strict 11/24, bay+crown 10/18; blue-glass (67,60,68) line covered and not measurable.

ZIP: **219,680,426 bytes**, sha256 `ee8a4b3d1fadb1d771687dd26eff0a3f0085c434f48a9fb5b5c930f1a403a7c8`, `APP_VERSION` 3.32.0.
