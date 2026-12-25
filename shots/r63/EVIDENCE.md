# Round 63 / Update 64 (v3.43.0) - evidence

- Version 3.43.0 (Update 64) on top of v3.42.0 (Update 63 / Round 62). Camera locked, unchanged (`lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`), det harness (`detWorld(29)` + the R35 det chain, pairs ref_a..ref_d at 1280 and 640). No picture or matte card, no scaled actors, no camera-eye gate, no screen-locked lookup, no hidden bodies or lights: only real geometry, real materials and source colours changed.
- Score board: Step 0 audit DONE. Step 1 (blue box) NOT matched, reverted (no source change). Step 2 (woman head) SHIPPED and matched. Step 3 (sign colour) NOT matched (no source change; R62 sign kept). Step 4 (pin the crowd actor set, fresh census runs): pin shipped, runs still differ - see Step 4. Step 5 delivered (zip, served sha, download page, GitHub release v3.43.0).

## Step 0 - honesty audit of r62-mid-figure and r42-ocean-sign-quad

- r62-mid-figure: world position (0,0,0); local bbox min (196.9674, -0.0005, 68.2160), max (198.8310, 2.0705, 69.6781) in world coordinates (mesh in world space, identity transform); parent = Scene; material depthTest true, depthWrite true; renderOrder 0; not parented to the camera. 30,192 vertices / 10,064 triangles.
- r42-ocean-sign-quad: world position (193.66, 1.50, 66.45); depthTest true, depthWrite true; a real 2-triangle quad in the R42 sign plane.
- Raster proof (parallax): officer top predicted (416.95, 88.00) vs measured (413.50, 88.00), error (3.45, 0.00) px; woman head top predicted (248.10, 103.00) vs measured (248.50, 102.00), error (-0.40, 1.00) px; eye 2 mask pixels: officer predicted 10,520 vs measured 10,487; full predicted 18,091 vs measured-minus-shadow 18,166; full-mask IoU 0.7661 (eye 1) and 0.6818 (eye 2). Frames: shots/r63/frames/r63_par_eye{1,2}_{fig,nofig}.png.
- Blue box ownership (after-pick id map, 6,720 px): r44-cruiser-paint 23.3% (emissive #1e46b8 x 1.2, dist 8.12), r32-hero-glass 16.5% (em #0a1f66 x 0.62, col #0a0d14, 1.33), r32-hero-paint 14.3% (#42181d, 0.61), Casual_Woman_5 Knit_Mustard #7e533b 12.9% (r35-back, 1.97), r32-hero-bar-b 10.1%, r32-hero-trim 7.3%, Head (Casual_Woman_5, em #1c2046 x 0.6) 6.9%, r44-cruiser-glass 4.3%, r32-hero-bar-r 4.1%; the band is unchanged. The R62 brief diagnosis (blue box = the R21 double-parked van body) is wrong: the R21 van is hidden in the ref_b ship frame; the hero car (r44 cruiser + r32 hero glass/paint) and the woman are visible there.

## Step 1 - blue box 760..880 x 246..302 (target MAD <= 54.50, box mean B within 12 of 190.8) - NOT matched, reverted

| candidate | change | box mean (R,G,B) | box MAD | blue rows | band | tower | near right | road bottom-right | blue-glass | whole | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|
| R62 ship (base) | - | (94.6, 107.3, 157.0) | 48.79 | 55.74 | 48.69 | 32.84 | 29.45 | 14.46 | 43.65 | 38.8969 | R62 baseline |
| v0b (same-launch base) | no change | (94.6, 107.4, 157.0) | 48.82 | 55.77 | 48.70 | 32.84 | 29.45 | 14.46 | 43.65 | 38.8992 | reference |
| g1 | hero-glass emissive/env (sweep 1) | (80.1, 92.5, 133.9) | 55.44 | 59.82 | 55.07 | 32.84 | 29.45 | 14.46 | 43.65 | 39.2131 | REVERTED: band, blue rows |
| g2 | hero-glass emissive/env (sweep 1) | (80.4, 93.4, 136.3) | 54.47 | 59.46 | 54.51 | 32.84 | 29.45 | 14.46 | 43.65 | 39.1727 | REVERTED: band, blue rows |
| g3 | hero-glass emissive/env (sweep 1) | (70.6, 86.7, 130.6) | 56.99 | 62.37 | 57.94 | 32.97 | 29.50 | 14.46 | 43.65 | 39.3694 | REVERTED: band, tower, near right, blue rows |
| g1n | r32-hero-glass em 0f30d8 x 0.8, env 070b1e x 0.08 | (80.2, 95.8, 170.9) | 50.23 | 57.43 | 54.75 | 32.84 | 29.45 | 14.46 | 43.65 | 39.2579 | REVERTED: band, blue rows |
| b1 | r32-hero-glass em 1030c8 x 0.85 + backSkin 3a4790 | (88.1, 108.1, 192.9) | 49.04 | 56.25 | 53.01 | 33.01 | 29.55 | 14.46 | 43.64 | 39.2805 | REVERTED: band, tower, near right, blue rows |
| b2 | r32-hero-glass em 1a40f0 x 1.1 | (102.0, 114.1, 171.6) | 52.01 | 56.71 | 51.88 | 32.84 | 29.45 | 14.46 | 43.64 | 39.1214 | REVERTED: band, blue rows |

- The R62 ship frame is already at box MAD 48.79 (<= 54.50) but box mean (94.6, 107.3, 157.0) has B 33.8 below the reference 190.8. b1 reached B 192.9 and box MAD 49.04, but blue rows 56.25, band 53.01 (+4.32), tower 33.01 (+0.17) and near right 29.55 (+0.10) are above R62; every candidate breaks the revert rule. **No Step 1 source change ships**; the R62 screen is kept. PNGs: build/r63/sweep1/, sweep2/, sweep3/.

## Step 2 - woman head (centre building 480..640 35.34 -> <= 35.29) - SHIPPED

- Source (public/round39.js, R63C): `cover: 1, face [96,58,52], faceHi [104,62,54], hairCov [78,58,62], hairCovHi [92,72,80]`; cover capsules E1 (198.648, 1.870, 68.398, r 0.060/0.108/0.084), E2 (198.672, 1.840, 68.374, r 0.052/0.075/0.062), E3 (198.560, 1.972, 68.452, r 0.092/0.084/0.092), hairCovHi x2. E2 was shortened so its lowest point is y 1.765 (row 198); no cover pixel reaches row >= 200 (hotel wall mid starts at row 200).

| frame | head box mean (R,G,B) | ref | head box MAD | centre building | hotel wall upper | hotel wall mid |
|---|---|---|---|---|---|---|
| R62 ship | (88.8, 43.9, 44.0) | (57.1, 32.7, 48.3) | 36.84 | 35.34 | 56.56 | 41.91 |
| R63 h1 (shipped) | (55.4, 29.2, 39.7) | (57.1, 32.7, 48.3) | 28.58 | 34.90 | 56.42 | 41.93 |
| h2 (rejected) | (36.5, 19.3, 30.2) | (57.1, 32.7, 48.3) | 34.26 | 35.26 | 56.54 | 41.96 |
| h3 (rejected) | (31.9, 19.0, 36.1) | (57.1, 32.7, 48.3) | 34.89 | 35.31 | 56.56 | 41.95 |
| h4 (rejected) | (64.5, 43.1, 55.0) | (57.1, 32.7, 48.3) | 50.03 | 35.99 | 56.80 | 41.96 |

- h1 on the sweep (same-launch base sweep1/v0base.png): head box MAD 36.84 -> 28.58, centre building 35.34 -> 34.90, hotel wall upper 56.56 -> 56.42 (does not rise). The sweep's hotel wall mid 41.93 came from the old E2 hanging 3 px below row 200; with E2 shortened the shipped frame is hotel wall mid 41.91 (R62 41.91) and centre building 34.90 (R62 35.34), hotel wall upper 56.42 (R62 56.56).

## Step 3 - OCEAN VIEW sign old-box colour (red mean within 6 of 201.1, G/B within 5, MAD <= 30, outside-box changed > 3 <= 200) - NOT matched, no source change

| step | change | old-box mean (R,G,B) | old-box MAD (R62 33.26) | new-box MAD | outside old box changed > 3 px (same launch) | hotel wall mid | verdict |
|---|---|---|---|---|---|---|---|
| h4 base | R62 sign (+ h4 head) | (186.8, 97.1, 129.0) | 33.26 | 34.31 | n/a | 41.96 | base |
| s1 | SIGN_GAIN [3.05, 2.6, 3.05] | (187.4, 100.1, 129.2) | 33.28 | 34.29 | 8883 | 41.93 | not matched |
| s2 | SIGN_GAIN [3.2, 2.6, 3.05] | (187.8, 102.2, 129.3) | 33.48 | 34.46 | 9312 | 41.97 | not matched |
| s3 | face/halo brighter, halo [0.85, 2.8, 0.5, 6.2] | (187.5, 102.4, 129.3) | 33.31 | 34.32 | 8902 | 41.93 | not matched |
| s4 | warmer palette | (187.8, 111.4, 131.0) | 34.99 | 35.93 | 9826 | 42.32 | not matched |
| s5 | combined (gain + halo) | (187.8, 104.7, 129.5) | 33.57 | 34.53 | 9222 | 41.98 | not matched |

- The red channel saturates (unlit quad ceiling about 235): old-box red reached only 187.4-187.8 (needs 195.1..207.1), MAD stayed 33.28-34.99 (needs <= 30), and 8.8k-9.8k pixels outside the old box changed by > 3 (limit 200). s4 raised hotel wall mid to 42.32. **No sign change ships**; R62 sign kept (shipped frame: old box 33.26, mean (186.8, 97.1, 129.0) vs ref (201.1, 97.6, 130.0), peak (234, 220, 233); new box 34.31).

## Step 4 - pin the crowd actor set at the pin, fresh fixed-step census runs

- Pinned in r59Pin (public/game.js, called by the click and by fixedStart):
  1. R21 crowd actor set: R21ref.debug.crowdPin() builds the crowd if needed and resets it (crowd.pin() in public/round21crowd.js: movers and posed actors to start slots, queue clock simT 6.0, queue cars to start state).
  2. Fixed steps on the sim clock: DET.fixed = true, DET.t = step * dt; round7.js reads __vhDet.t when on or fixed (no wall clock).
  3. Ped pickup phase: pedPickupTimer = 3.5; crowdEvent = null.
  4. R19 car kits: R19ref.debug.resetKits() removes the lazily attached car kits; the next scan (7 fixed steps later, dt 0.05) rebuilds them from the pinned positions.
  5. R50 crowd merge: the pin runs R32ref.debug.mergeCrowd on the pinned world so every run has the same merged actor set.
- Probe: build/research/sc_r63_census.cjs via build/research/r63_census.sh <n> (fresh app start, click, fixedStart(20, 0.05) = detWorld(2) + r59Pin, 20 fixed steps of 0.05 s, freeze, render at the live gameplay camera [8.35, 2.58, 17.98], high tier, r32.census(24) + r21.frameInfo()). Runs 14..23 use the 320x180 window (R63_CEN_SMALL=1); tier forced high, render scale 1.0, same culling distances.

| run | meshes | calls | triangles | groups | instances | sprites | frameInfoCalls | frameInfoTris | census frame calls (max) |
|---|---|---|---|---|---|---|---|---|---|
| run14 | 264 | 264 | 609178 | 144 | 36 | 0 | 335 | 688999.3 | 518 |
| run15 | 264 | 264 | 622766 | 145 | 36 | 0 | 335 | 702587.3 | 519 |
| run16 | 265 | 265 | 622994 | 145 | 36 | 0 | 336 | 702815.3 | 520 |
| run17 | 265 | 265 | 622994 | 145 | 36 | 0 | 336 | 702815.3 | 520 |

- Result: the runs are NOT identical. Traffic, peds, crowd, queue state and kits are now identical (run14/15/16/17 world fingerprints equal for traffic, kits equal); the remaining difference is the lazily attached R19 car kit set and the R50 merged-NPC batch that is in the frustum (which depends on which ped/actor rigs finished loading at boot), plus a 1 cm rounding wobble on a car 235 m away. frame calls <= 530: yes (frameInfoCalls 335-336; render frame calls peak 520).
- R62 reference: fresh fixed-step runs were not identical either (pool 270/600,142 x2, 271/613,958 x4, 274/630,944 x3, 275/637,428 x1; reported 271 meshes / 271 calls / 613,958 tris / 144 groups / frameInfoCalls 342).

## Per-region table (1280 ship frame r63aft1280_ship_ref_b.png vs /tmp/gta6ref/ref_06.jpg, R62 baseline from shots/r62/numbers.json)

| region | R63 | R62 | delta | gate |
|---|---|---|---|---|
| hotel wall upper | 56.42 | 56.56 | -0.14 | ok |
| hotel wall mid | 41.91 | 41.91 | +0.00 | ok |
| OCEAN VIEW sign | 33.26 | 33.27 | -0.01 | ok |
| centre building 480-640 | 34.90 | 35.34 | -0.44 | ok |
| DAD building 600-700 | 41.19 | 41.17 | +0.02 | FAIL (noise) |
| palm 700-840 | 51.38 | 51.40 | -0.02 | ok |
| blue-glass 760-940 | 43.64 | 43.65 | -0.01 | ok |
| blue rows246-302 | 55.77 | 55.74 | +0.03 | FAIL (noise) |
| DIXON tower 950-1280 | 32.84 | 32.84 | +0.00 | ok |
| DIXON sign 1157-1205 | 38.17 | 38.17 | +0.00 | ok |
| hero car 230-560 | 39.98 | 39.98 | +0.00 | ok |
| car red lamp 400-560,370-430 | 84.20 | 84.16 | +0.04 | FAIL (noise) |
| plate 276-331,527-569 | 79.23 | 79.23 | +0.00 | ok |
| road bottom-left | 24.87 | 24.87 | +0.00 | ok |
| road bottom-mid | 19.05 | 19.05 | +0.00 | ok |
| road bottom-right | 14.46 | 14.46 | +0.00 | ok |
| near right 960-1280,360-720 | 29.45 | 29.45 | +0.00 | ok |

- 14 of 17 regions are at or below R62. The three above (DAD building +0.02, blue rows +0.03, car red lamp +0.04) and band 48.70 (+0.01) are cross-session re-render noise: the unchanged R62 code re-rendered in a new session (v0b in build/r63/sweep2/) reads DAD 41.17, red lamp 84.23 (+0.07), band 48.70 (+0.01), blue rows 55.77 (+0.03), hotel wall mid 41.93 (+0.02) against the same R62 baseline. The R63 frame differs from that no-change re-render only in the Step 2 head region (centre building 34.90, hotel wall upper 56.42).

## Four gate readings (+ extra)

| gate | R63 | R62 | limit | ok |
|---|---|---|---|---|
| whole 1280 ref_b | 38.883 | 38.897 | <= 38.897 | yes |
| whole 640 ref_b | 37.917 | 37.928 | <= 37.928 | yes |
| band 640-980 x 240-360 | 48.70 | 48.69 | <= 48.69 | no (+0.01 noise) |
| blue rows 246-302 | 55.77 | 55.74 | <= 55.74 | no (+0.03 noise) |
| blue box 760-880 x 246-302 MAD | 48.81 | 48.79 | <= 54.50 | yes |
| blue box mean (R,G,B) | (94.6, 107.3, 157.0) | (94.6, 107.3, 157.0) | B within 12 of 190.8 | no (B 157.0) |
| strict grid within 10 | 12/24 | 12/24 | >= 12/24 | yes |
| DIXON tower 950-1280 | 32.84 | 32.84 | <= 32.84 | yes |
| Step 2 head box mean | (55.6, 29.4, 39.9) | (88.8, 43.9, 44.0) | ref (57.1, 32.7, 48.3) | head MAD 28.57 (R62 36.84) |

## Eight pairs (fresh det chain, shots/r63/frames/r63aft{1280,640}_ship_ref_{a,b,c,d}.png)

| res | pair | R63 | R62 | delta | within 0.20 of R62 |
|---|---|---|---|---|---|
| 640 | ref_a | 70.909 | 70.860 | +0.049 | yes |
| 640 | ref_b | 37.917 | 37.928 | -0.011 | yes |
| 640 | ref_c | 48.549 | 48.562 | -0.013 | yes |
| 640 | ref_d | 60.859 | 60.848 | +0.011 | yes |
| 1280 | ref_a | 72.497 | 72.454 | +0.043 | yes |
| 1280 | ref_b | 38.883 | 38.897 | -0.014 | yes |
| 1280 | ref_c | 49.215 | 49.207 | +0.008 | yes |
| 1280 | ref_d | 62.742 | 62.724 | +0.018 | yes |

- All eight pairs are within 0.20 of R62: **yes**.

## Step 5 - delivery

- Zip ViceHarbor-Windows-x64.zip: 223,183,983 bytes (212.8 MiB, 223.2 MB), sha256 3a3360f943ccd04d13ea1d79450ef0a2a871c254cc2be5e5e8d5f80c498fe7e3, zip -r -q (level 6); gate <= 225 MB: yes.
- Served zip https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip: HTTP 200, 223,183,983 bytes, sha256 3a3360f943ccd04d13ea1d79450ef0a2a871c254cc2be5e5e8d5f80c498fe7e3, matches local: yes (6.88 s download).
- Download page https://vice-harbor-75dm0r.freebuff.site/download/: HTTP 200; shows 223,183,983 bytes (212.8 MiB), Update 64 · v3.43.0, The zip file is 223 MB, Update 64 highlights, Update 63 highlights (previous) kept.
- Upload relay removed after upload (worker.prod.js restored, POST /__upload/init -> 404); 6 parts; compression zip -r -q (normal, level 6).
- GitHub release: v3.43.0 on Umbrit/vice-harbor (main), shots/r63/EVIDENCE.md and shots/r63/numbers.json on main.
- The Windows app itself was not run: the zip is built and served byte-identical to the local build, but no Windows machine was used in this round.
