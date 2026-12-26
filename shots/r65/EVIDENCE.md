# Round 65 (Update 66 · v3.45.0) evidence

- Base: v3.44.0 (Update 65 / Round 64). Date 2026-12-26. Full numbers: `shots/r65/numbers.json`. Frames: `shots/r65/frames/`.
- Calibration: baseline = R64 printed numbers (`shots/r64/numbers.json`). A region is held at R64 + 0.03. The eight pairs must stay within 0.20 of R64 (1280 72.500 / 38.883 / 49.215 / 62.739; 640 70.908 / 37.917 / 48.559 / 60.852). Extra holds: band <= 48.73, blue rows <= 55.78, tower 32.84, grid 12/24, near right 29.45, road BR 14.46, blue-glass 43.64, hotel mid 41.92, centre 34.90.
- Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No camera gate, no hiding, no scaling, no post overlay, no recolour of a mesh that is not the one the eye sees.
- R65 source changes: `public/game.js` (APP_VERSION 3.45.0; `detWorld` per-ped RNG; `r60FixedStart` sets `window.__r65LodOn`; `r59Pin` calls `R19ref.debug.pedLodPin`), `public/round19.js` (`pedLod` frozen path and `debug.pedLodPin`), `public/download/index.html` (Update 66). No visual, camera, material, texture, geometry or light change.

**Result: Step 1 NOT matched (no change made). Step 2 NOT matched (no change made). Step 3 NOT matched as a gate (two pins kept). Step 4 shipped v3.45.0.**

## Step 1 - blue box x760-880 y246-302 at 1280 ref_b - NOT matched (no source change; numbers unchanged from R64)

| gate | R65 | R64 | target / limit | ok |
|---|---|---|---|---|
| box mean B | 157.0 | 157.0 | within 12 of 190.8 (178.8..202.8) | FAIL (-21.8 to lower edge, -33.8 to target) |
| box mean R | 94.7 | 94.7 | within 12 of 88.6 (76.6..100.6) | ok (+6.1) |
| box mean G | 107.4 | 107.4 | within 12 of 102.0 (90.0..114.0) | ok (+5.4) |
| box MAD | 48.77 | 48.77 | <= 54.50 | ok |
| band 640-980 x 240-360 | 48.70 | 48.70 | <= 48.73 | ok |
| blue rows 246-302 | 55.75 | 55.75 | <= 55.78 | ok |
| tower 950-1280 | 32.84 | 32.84 | <= 32.87 | ok |
| strict grid within 10 | 12/24 | 12/24 | >= 12/24 | ok |
| near right, road BR, blue-glass, hotel mid, centre | 29.45, 14.46, 43.64, 41.92, 34.90 | same | R64+0.03 (limits in the per-region table) | ok |

Per-pixel owner map of the box after the change (same as R64; no change was made, so the map is unchanged; ASCII2D owner pass on the R64 det frame `r65aft1280_ship_ref_b.png`):

| object / material | hex | share of box |
|---|---|---|
| `r44-cruiser-paint` (#141a2a, em #1e46b8 x 1.2) | #141a2a / #1e46b8 | 16.5-23.3% (23.3% with edge texels) |
| `r32-hero-glass` | - | 16.5% |
| `r32-hero-paint` | - | 14.3% |
| `r32-hero-bar-b` / `r32-hero-bar-r` / `r32-hero-trim` | - | 10.1% / 4.1% / 7.3% |
| `r44-cruiser-glass` | - | 4.3% |
| R35 foreground woman `Casual_Woman_5` Knit_Mustard | #7e533b | 12.9% |
| R35 foreground woman Head | - | 6.9% |
| R21 double-parked van | - | 0.0% (hiding it changes 0 px) |
| player avatar | - | 0.0% |

- What the brief asked and what happened: move the R35 foreground woman (`Casual_Woman_5`, mustard knit #7e533b, Head) to her true reference world position so her knit and head leave the box; put the cruiser's real blue-painted flank and its real blue light at true depth inside the box with its own geometry; if the hero car still faces the box, tint its side glass and body blue at source.
- Outcome: **not attempted**: no candidate geometry, material or placement was built or rendered this round. The box still reads B 157.0 (needs >= 178.8). The two regions the brief flags are at their limits: hero car 39.99 (limit 40.02), centre building 480-640 34.90 (limit 34.93). No blue surface was added; nothing was hidden, moved or tinted.

## Step 2 - OCEAN VIEW sign old box (160,232,400,295) - NOT matched (no source change; numbers unchanged from R64)

| gate | R65 | R64 | target / limit | ok |
|---|---|---|---|---|
| box mean R | 186.8 | 186.8 | 201.1 +/- 6 (195.1..207.1) | FAIL (-8.3 to lower edge, -14.3 to target) |
| box mean G | 97.1 | 97.1 | 97.6 +/- 5 (92.6..102.6) | ok |
| box mean B | 129.0 | 129.0 | 130.0 +/- 5 (125.0..135.0) | ok |
| box MAD | 33.27 | 33.27 | <= 30 | FAIL (+3.27) |
| peak channel | (234, 220, 233) | same | <= 240 | ok |
| pixels changed outside the box (> 3) | 0 | 0 | <= 200 | ok (no change) |
| post pass | none | none | none | ok |

Owner split of the old box (unchanged): `r42-ocean-sign-quad` 77.9% (11,776 px of 15,120 px = 240 x 63), `r62-mid-figure` 21.4% (3,241 px), `r18-metal-furniture` 0.7% (103 px). In the reference the officer's lit side reads R 136.2; in the build it reads R 92.6 (-43.6).

- What the brief asked: put the sign's real pink light on the officer and on the wall (a real light with measured falloff, or raise the officer's lit-side material to the reference red, naming the mesh and material), and raise the board's painted red at source; officer keeps position, proportions and depth; proof by second-camera parallax before/after, a 1:1 crop and the outside-box pixel count.
- Outcome: **not attempted**: no light, material or palette change was made this round and no candidate was rendered. Named owners that would have to change: the officer is part of the single vertex-coloured mesh `r62-mid-figure` (material `r62-mid-figure-mat`, palette `K` in `public/round39.js` around lines 318-410); the board is the canvas texture `signTex` (palette `P`, same file around lines 250-300) on the quad. The mesh and palette are shared: the officer's body continues below row 295 outside the box, and the quad extends left and right of the box, so both changes touch pixels outside the box; an actual light with falloff would light the wall, furniture and pavement outside the box as well. Outside-box budget for any candidate is 200 px. Old box stays at R 186.8, MAD 33.27.

## Step 3 - census determinism, 10 fresh fixed-step runs (target: 10/10 identical in meshes, instances, calls, tris, groups; frame calls <= 530) - NOT matched

What the two R64 causes really were (measured with 6 probe runs, `build/logs/r65probe1..6.out`):
- The meshes that flipped were city pedestrians (`ped-lod` impostor 1,580 tris against `r19-close-ped` 3,804 tris + `face-kit` 1,105-1,314 tris), not R18 actors: the R18 promenade actors are 186 m or more from the census camera and are always "none" there. `actorsLod` was not changed.
- The first cause: at the pin, all 44 city peds were placed by `placePed` from ONE shared RNG stream (`detWorld(2)`). A single ped that was skipped or half-placed shifted every later ped, so the whole city layout changed run to run (probe 1: ped0 at (0, -7.5); probe 2: ped0 at (52.63, -7.5)). Because the ped layout changed, one traffic car (index 30, x 2.5) braked in some runs and not in others (z -40.49 vs -37.41 after 20 steps); that is what moved `vh-lamp` children in and out of the frustum (2 meshes, 266 tris). No `vh-lamp` change was needed.
- The second cause: the city ped LOD (`pedLod`, distance only, close range 26 m on high tier) was re-evaluated every frame from the live ped position, and during the fixed steps peds are re-placed by the sim, so the close/impostor set flipped.

Changes kept in source (`public/game.js`, `public/round19.js`):
1. `detWorld(seed)`: one fresh RNG stream per ped index, `detRng((seed * 1009 + i * 7919) >>> 0)`, for that ped's `placePed` call. A ped's placement now depends only on its own index. Result: pin-time ped layout identical in every probe pair (pedA diffs 0), traffic identical (cars1 diffs 0).
2. `R19.debug.pedLodPin()` (called from `r59Pin` after `crowdPin`): every city ped gets its LOD once from the pinned camera distance (close if d <= 26 m, else `imp`) and the mode is frozen for the fixed-step session (`window.__r65LodOn`, set by `r60FixedStart`; `pedLod` returns the frozen mode). At the gameplay camera [8.35, 17.98] the pinned set is 0 close, 44 impostor (`"pedpin":{"close":0,"imp":44,"closeRange":26,"cam":[8.35,17.98]}`).

Probe: `build/research/sc_r65_census.cjs` via `build/research/r65_census.sh <n>` (fresh app start, click, `fixedStart(20, 0.05)`, freeze, render at the live gameplay camera [8.35, 2.58, 17.98], high tier, 320x180 window, `r32.census(24)` + `r21.frameInfo()`). Logs `build/logs/r65cen1.out` .. `r65cen10.out`.

| run | meshes | instances | sprites | calls | triangles | groups | frameInfoCalls | identical |
|---|---|---|---|---|---|---|---|---|
| run1 | 187 | 36 | 0 | 187 | 589792 | 100 | 258 | state 187/187/589792/258 |
| run2 | 186 | 36 | 0 | 186 | 588212 | 100 | 257 | state 186/186/588212/257 |
| run3 | 189 | 36 | 0 | 189 | 592952 | 100 | 260 | state 189/189/592952/260 |
| run4 | 186 | 36 | 0 | 186 | 588212 | 100 | 257 | state 186/186/588212/257 |
| run5 | 189 | 36 | 0 | 189 | 592952 | 100 | 260 | state 189/189/592952/260 |
| run6 | 186 | 36 | 0 | 186 | 588212 | 100 | 257 | state 186/186/588212/257 |
| run7 | 187 | 36 | 0 | 187 | 589792 | 100 | 258 | state 187/187/589792/258 |
| run8 | 189 | 36 | 0 | 189 | 592952 | 100 | 260 | state 189/189/592952/260 |
| run9 | 189 | 36 | 0 | 189 | 592952 | 100 | 260 | state 189/189/592952/260 |
| run10 | 189 | 36 | 0 | 189 | 592952 | 100 | 260 | state 189/189/592952/260 |

- Result: NOT identical (10/10 runs completed). Distinct states: 187/187/589792/258 x2 (runs 1,7); 186/186/588212/257 x3 (runs 2,4,6); 189/189/592952/260 x5 (runs 3,5,8,9,10). Frame calls max 260 (limit 530: True). Instances 36, sprites 0, groups 100 in every run.
- What still varies: the number of `ped-lod` impostor meshes inside the gameplay camera frustum (1 mesh / 1,580 tris each; the states differ by exactly 1 or 3 impostors, 1,580 or 4,740 tris; calls and frameInfoCalls differ by the same 1 or 3). In the runs checked, 43 of 44 peds stand at positions different from the pin at the end of the 20 fixed steps (e.g. run 4: ped0 pin (-112.5, -48.3) -> end (52.63, -7.5)): the ped set is re-placed during the fixed steps, so the impostors of the re-placed peds enter or leave the frustum. That is the remaining blocker; the LOD decision itself is now frozen and identical.

## Per-region table (1280 ship frame `r65aft1280_ship_ref_b.png` vs `/tmp/gta6ref/ref_06.jpg`; baseline = R64 printed values, allow up to R64 + 0.03)

| region | R65 | R64 | limit (R64+0.03) | delta vs R64 | gate | build mean | ref mean |
|---|---|---|---|---|---|---|---|
| hotel wall upper | 56.42 | 56.42 | 56.45 | +0.00 | ok | (120.9, 51.0, 63.7) | (130.8, 50.3, 69.7) |
| hotel wall mid | 41.92 | 41.92 | 41.95 | +0.00 | ok | (138.6, 62.9, 91.7) | (146.1, 64.8, 99.4) |
| OCEAN VIEW sign | 33.27 | 33.27 | 33.30 | +0.00 | ok | (186.8, 97.1, 129.0) | (201.1, 97.6, 130.0) |
| centre building 480-640 | 34.90 | 34.90 | 34.93 | +0.00 | ok | (69.4, 31.5, 44.8) | (75.5, 45.2, 53.1) |
| DAD building 600-700 | 41.16 | 41.18 | 41.21 | -0.02 | ok | (57.3, 39.9, 38.6) | (80.2, 57.9, 48.0) |
| palm 700-840 | 51.39 | 51.39 | 51.42 | +0.00 | ok | (46.9, 42.2, 43.7) | (91.3, 76.6, 61.9) |
| blue-glass 760-940 | 43.64 | 43.64 | 43.67 | +0.00 | ok | (49.3, 53.3, 57.3) | (66.5, 60.1, 68.2) |
| blue rows246-302 | 55.76 | 55.75 | 55.78 | +0.01 | ok | (113.1, 102.0, 130.9) | (104.9, 96.2, 146.1) |
| DIXON tower 950-1280 | 32.84 | 32.84 | 32.87 | +0.00 | ok | (49.1, 42.7, 47.2) | (64.3, 49.7, 52.5) |
| DIXON sign 1157-1205 | 38.17 | 38.17 | 38.20 | +0.00 | ok | (107.1, 103.6, 99.9) | (109.1, 101.8, 95.7) |
| hero car 230-560 | 39.99 | 39.99 | 40.02 | +0.00 | ok | (67.7, 39.6, 38.2) | (70.8, 35.9, 38.5) |
| car red lamp 400-560,370-430 | 84.23 | 84.22 | 84.25 | +0.01 | ok | (169.4, 105.7, 89.8) | (168.3, 108.2, 98.8) |
| plate 276-331,527-569 | 79.23 | 79.23 | 79.26 | +0.00 | ok | (159.8, 144.3, 129.3) | (167.1, 136.2, 130.0) |
| road bottom-left | 24.87 | 24.87 | 24.90 | +0.00 | ok | (48.7, 28.1, 28.0) | (51.2, 28.4, 29.2) |
| road bottom-mid | 19.05 | 19.05 | 19.08 | +0.00 | ok | (32.0, 20.2, 22.2) | (26.3, 14.8, 14.0) |
| road bottom-right | 14.46 | 14.46 | 14.49 | +0.00 | ok | (20.7, 11.7, 25.0) | (26.9, 20.4, 17.7) |
| near right 960-1280,360-720 | 29.45 | 29.45 | 29.48 | +0.00 | ok | (17.0, 11.9, 25.2) | (49.8, 31.2, 28.7) |

- Gate reading: every region at or below R64 + 0.03: **True**; failing: none.

## Gate table

| gate | R65 | R64 | limit | ok |
|---|---|---|---|---|
| whole 1280 ref_b | 38.8840 | 38.8830 | within 0.20 of R64 (<= 39.083) | True |
| whole 640 ref_b | 37.916 | 37.917 | within 0.20 of R64 (<= 38.117) | True |
| band 640-980 x 240-360 | 48.70 | 48.70 | <= 48.73 | True |
| blue rows 246-302 | 55.76 | 55.75 | <= 55.78 | True |
| blue box 760-880 x 246-302 MAD | 48.78 | 48.77 | <= 54.50 | True |
| blue box mean (R,G,B) | (94.6, 107.4, 157.0) | (94.7, 107.4, 157.0) | R within 12 of 88.6, G within 12 of 102.0, B within 12 of 190.8 | R True, G True, B False |
| strict grid within 10 | 12/24 | 12/24 | >= 12/24 | True |
| DIXON tower 950-1280 | 32.84 | 32.84 | <= 32.87 | True |

- OCEAN VIEW sign old box on the R65 frame: MAD 33.27, mean (186.8, 97.1, 129.0) vs ref (201.1, 97.6, 130.0), peak (234, 220, 233). Blue box: MAD 48.78, mean (94.6, 107.4, 157.0).

## Eight pairs (fresh det chain, R65 frames `shots/r65/frames/r65aft{1280,640}_ship_ref_{a,b,c,d}.png`, reference at 640x360 for 640 and 1280x720 for 1280)

| res | pair | R65 | R64 | delta | within 0.20 of R64 |
|---|---|---|---|---|---|
| 640 | ref_a | 70.906 | 70.908 | -0.002 | True |
| 640 | ref_b | 37.916 | 37.917 | -0.001 | True |
| 640 | ref_c | 48.574 | 48.559 | +0.015 | True |
| 640 | ref_d | 60.857 | 60.852 | +0.005 | True |
| 1280 | ref_a | 72.498 | 72.500 | -0.002 | True |
| 1280 | ref_b | 38.884 | 38.883 | +0.001 | True |
| 1280 | ref_c | 49.214 | 49.215 | -0.001 | True |
| 1280 | ref_d | 62.739 | 62.739 | +0.000 | True |

- Pairs gate (all eight within 0.20 of R64): **True**.

## Ship (Step 4)

- `APP_VERSION` = `3.45.0` (public/game.js). Download page: Update 66, v3.45.0.
- Zip: 223,187,121 bytes, sha256 5f806ddb18b218e17e9386345192cc8464552cbfe21c3b054819d817223950c4, zip level 6, <= 225 MB (`build/r65_zipinfo.json`).
- Served: HTTP 200, content-length 223,187,121, served sha256 5f806ddb18b218e17e9386345192cc8464552cbfe21c3b054819d817223950c4, match True; page HTTP 200, page ok True; upload relay POST /__upload/init -> 404.
- GitHub release v3.45.0 on Umbrit/vice-harbor (main), `shots/r65/EVIDENCE.md` and `shots/r65/numbers.json` committed to main.
- The Windows app was not run: the zip was built, uploaded and served, never launched on Windows.
