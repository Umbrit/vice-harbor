# Round 61 / Update 62 (v3.41.0) - evidence

- Camera locked, unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`, 1280 det harness (`detWorld(29)` after the click). No 2D card, no scaling to fit a picture, no screen-locked lookup, no camera-eye gate, no hidden or moved content. R61 edits: two source-material edits only (`round35.js` cruiser emissive; `round39.js` OCEAN VIEW overlay R gain + `signTex()` bg R) and `APP_VERSION` 3.41.0. No mesh, instance, actor or light was added, removed, moved or scaled (net mesh/call counts identical to R60).
- **Step 1 (audit of the R59->R60 ref_b move): honest, kept, nothing reverted.** Whole-frame 1280 ref_b MAD 40.788 -> 40.468 (-0.3198) decomposes exactly into the declared r39 hotel-facade wall / return-wall / OCEAN sign source edits: OCEAN sign box (160,232,400,295) -0.1196, rest of the wall boxes (20..560 x 20..320) -0.1436, facade edge strips outside those boxes -0.0565 (sum -0.3197; rounding). 381 changed pixels above noise (|d| > 8): r39-hotel-facade 186, r18-sign-ocean-view 96, r18-hotel-metal-trim 63 (AA edge on the glazing bars in front of the sign), all other first-hit meshes <= 5 px each; 120 control pixels on unedited meshes: max |d| 109.00. Camera, renderer, post chain, TAA and overlay gates: identical (66 state keys compared, 1 differences). Actor-drawn proof at ref_b: R32 hero actors 9 of 9 drawn, r32 actor code unchanged since R59/R60; crowd-actor snapshot identical in the R59 and R61 probes for all 91 listed actors (51 actor groups drawn when shown alone against an all-hidden base; 19 on-screen); frameInfo at ref_b: R59 replica 817 calls / 1,655,078.67 tris / 7311 meshes (971 visible, 97 instanced) and R61 816 / 1,653,506.67 / 7307 (973 visible, 97 instanced) - the +-4 mesh / 1 call difference is the actor close-body LOD swap phase between snapshots (per-actor draw state identical for all 91); the R61 edits add or remove no mesh.
- **Step 2 (blue rows, shipped):** raycast of box 760..880 x 246..302: `r44-cruiser-paint` (MeshStandardMaterial) and `r44-cruiser-glass` on the parked police cruiser (`r44-cruiser` in `r35-root`) draw the box, plus the Casual_Woman_5 mustard top and `r32-hero-bar-b` at the edges. Source fix: cruiser paint emissive 0x0f1f58 -> 0x1e46b8 (x1.2) and glass emissive 0x1a34a0 -> 0x5646a8 (x1.5) in round35.js. Box mean before (R60) (83.6, 96.8, 154.0) -> after (94.6, 107.3, 156.9), reference (88.6, 102.0, 190.8); blue rows **55.77** (R60 56.42, gate 56.41, margin **0.64**); noise: 3 reps in one process byte-identical (blue rows 55.774, spread **0.000**); 3 fresh processes blue rows 55.744 / 55.776 / 55.761 (spread **0.032**), box MAD 48.75 / 48.84 / 48.79, pixel max |d| 107..108; band 48.70. No other pair or region raised.
- **Step 3 (OCEAN VIEW sign red, shipped):** new measurement box (160,232,396,302) covers every reference letter incl. the trailing "H" (white letter runs x 372..385, rows 262..300); old box (160,232,400,295). Reference: old mean (201.1, 97.6, 130.0) peak (255, 249, 255); new mean (199.2, 96.3, 127.9) peak (255, 249, 255) p99 R 254.0. Stage chain on a letter ray (px 508,262): texture core (255,255,255) [srgb map] -> overlay colour R = 0.95 x overK[0] 0.7705 = 0.73197 (G 0.88 x 0.7547, B 0.87 x 0.8631) -> sRGB encode 222; the overlay mesh is drawn after the post chain with toneMapped false, so tone mapping / the post S-curve never touch it. The 222 clamp was the r53 overlay R gain 0.95 against the r53 overlay overK darkening (0.7705), not texture, emissive or post. Change: overMat R gain 1.2667 (0.97599 after overK -> 252.6 -> rendered 252) and canvas bg R 237 -> 209 (rendered bg unchanged ~206). Result: letter peak R **252** (R60 222, reference 255/249 p99 254), G/B box means in the new box (97.8, 129.0) (within 1.0 of 98/130; old box 101.1, 131.8), old-box MAD 52.71 (R60 52.76, R59 60.05), new-box MAD 51.66 (R60 51.69, R59 57.98), whole-frame MAD 40.462 (R60 40.468). Honest side effect: the O and C letters (rows 258..300, x ~80..165) sit where the reference shows the blue-polo officer, so the brighter letters cost the hotel-wall-mid box +0.16 (55.37 vs R60 55.21); no other region moved more than 0.02.
- **Step 4 (hotel mid, NOT shipped; attempted and reverted):** three real-geometry variants of a world-fixed blue-polo officer built from the existing primitive body (unlit vertex-colour figure at x 198.19, z 69.72) were probed: b1/b2 (main scene only) mid 57.79 / 58.11 (worse); b3 had a build error (no figure); b4 (figure + twin mesh drawn in the sign overlay pass with depthTest off) visible but mid **57.49** vs 55.21. Blockers: (1) the r53 sign overlay is drawn after post with depthTest off and paints the sign quad over anything in front of it; (2) the primitive stand-in reads worse than the missing figure. Reverted: no bystander code in the shipped build. Hotel wall mid stays at 55.37; no region improves by >= 2.0 against R60 this round - say plainly: nothing shipped for the >= 2.0 target, Step 4 blocked by the overlay and by figure fidelity.

## Step 1 - audit tables (1280 ref_b, R59 det frame vs R60 det frame)

- Decomposition (MAD, R59 -> R60 -> delta):
  - whole frame: 40.7880 -> 40.4682 (-0.3198)
  - OCEAN sign box (160..400, 232..295): 60.0460 -> 52.7558 (-7.2902); contribution to whole --0.1196
  - wall boxes (20..560, 20..320): 57.5579 -> 56.0604 (-1.4976); contribution -0.2633 (of which sign box -0.1196, rest of wall boxes --0.1436)
  - outside the wall boxes (incl. facade edge strips: rows 0..20 top, x<20, rows 320..360): 37.2115 -> 37.1429 (-0.0686); contribution -0.0565
  - signed check: wall boxes -0.2633 + outside -0.0565 = -0.3198 = whole-frame delta
- Per region (MAD R59 -> R60, delta):
  - whole: 40.788 -> 40.468 (-0.320)
  - sign_box: 60.046 -> 52.756 (-7.290)
  - wall_mid: 58.173 -> 55.213 (-2.960)
  - wall_upper: 57.148 -> 56.625 (-0.523)
  - blue_rows: 56.411 -> 56.420 (+0.009)
  - tower: 32.840 -> 32.840 (+0.000)
  - centre_bld: 35.286 -> 35.296 (+0.010)
  - right_low: 30.412 -> 30.413 (+0.000)
  - left_below_sign: 39.131 -> 39.083 (-0.048)
- Per row band, 20 px rows (whole-frame delta / wall x 20..560 delta / sign x 160..400 delta); only rows where anything changed:
  - rows 000..19: whole -1.097, wall -2.077, sign +0.064
  - rows 020..39: whole -0.672, wall -1.580, sign +0.105
  - rows 040..59: whole -0.102, wall -0.493, sign +0.132
  - rows 060..79: whole -0.176, wall -0.413, sign +0.019
  - rows 080..99: whole -0.033, wall -0.075, sign -0.143
  - rows 100..119: whole -0.029, wall -0.079, sign -0.172
  - rows 120..139: whole -0.089, wall -0.201, sign -0.372
  - rows 140..159: whole -0.201, wall -0.468, sign -0.178
  - rows 160..179: whole -0.218, wall -0.514, sign -0.058
  - rows 180..199: whole -0.347, wall -0.884, sign +0.073
  - rows 200..219: whole +0.204, wall -0.079, sign -0.053
  - rows 220..239: whole -0.758, wall -1.730, sign -2.456
  - rows 240..259: whole -2.847, wall -6.217, sign -7.501
  - rows 260..279: whole -3.245, wall -7.144, sign -9.515
  - rows 280..299: whole -2.621, wall -5.854, sign -4.835
  - rows 300..319: whole +1.210, wall +3.265, sign +3.028
  - rows 320..339: whole -0.470, wall -0.895, sign -0.007
  - rows 340..359: whole -0.023, wall -0.043, sign -0.009
  - rows 380..399: whole +0.006, wall +0.008, sign +0.015
  - rows 400..419: whole +0.003, wall +0.008, sign +0.013
  - rows 420..439: whole +0.006, wall -0.007, sign -0.000
  - rows 460..479: whole -0.006, wall -0.008, sign -0.008
  - rows 480..499: whole -0.004, wall -0.006, sign -0.014
- Per-mesh attribution of the 381 changed pixels (first mesh hit at each pixel, |d| > 8):
  - `r39-hotel-facade`: 186 px (mean |d| 46.5)
  - `r18-sign-ocean-view`: 96 px (mean |d| 66.2)
  - `r18-hotel-metal-trim`: 63 px (mean |d| 26.3)
  - `Casual_Woman_5<Casual_Woman_Body<Casual_Woman<r32-actor-phone`: 5 px (mean |d| 20.8)
  - `Head<Neck<Chest`: 4 px (mean |d| 13.2)
  - `Casual_Woman_5<Casual_Woman_Body<Casual_Woman<r32-actor-sitBoot`: 4 px (mean |d| 17.0)
  - `r18-metal-furniture`: 4 px (mean |d| 50.2)
  - `r34-cream<r34-root`: 3 px (mean |d| 13.7)
  - `r32-hero-lamp-clusters<r32-hero-car<r32-root`: 3 px (mean |d| 24.3)
  - `r18-condo`: 2 px (mean |d| 10.5)
  - `r31-block-low<r31-towers<r31-root`: 2 px (mean |d| 16.5)
  - `Casual_Woman_2<Casual_Woman_Body<Casual_Woman<r32-actor-sitBoot`: 1 px (mean |d| 12.0)
  - `r35-palm2<r35-root`: 1 px (mean |d| 9.0)
  - `r18-hotel-trim`: 1 px (mean |d| 10.0)
  - `r32-hero-bar-r<r32-hero-car<r32-root`: 1 px (mean |d| 9.0)
  - `r19-close-ped<Casual_Woman<r21-actor-34`: 1 px (mean |d| 19.0)
  - `r32-hero-paint<r32-hero-car<r32-root`: 1 px (mean |d| 35.0)
  - `r32-hero-taillens<r32-hero-car<r32-root`: 1 px (mean |d| 16.0)
  - `Casual_Woman<r35-bikini<r35-root`: 1 px (mean |d| 18.0)
  - `r32-hero-glow<r32-hero-car<r32-root`: 1 px (mean |d| 9.0)
  - control, 120 px on meshes not edited by R60: mean |d| 3.275, max |d| 109.000.
- Source edits that account for every changed mesh: `round39.js` `buildHotel()` wall vertex colours (wallCol lower-storey correction +46 R on z 64.9..66.3, -84 R on the north end, +18/-13/+26 hot wall), return-wall box split (lower storey 0.05..2.20 m [112,56,72]/[84,40,54], upper kept), `signTex()` bg `#d03656` -> `#ed4c71`, letters fs 154 -> 126, width 900 -> 738, y 178 -> 171, single soft glow instead of two fat ones, core `#ffe6ef` -> `#ffffff`; `round39` overlay colour 0.95/0.88/0.87 gains. `r18-hotel-metal-trim` is not edited: its 63 changed pixels are AA edge pixels where it is the first ray hit in front of the changed sign/wall. `game.js` R60FS fixed-step census block and APP_VERSION only.
- State diff R59 -> R61 at ref_b: [{"key": "r21.frames", "r59": 24, "r61": 25}]
- Crowd-actor draw state identical R59 -> R61 for all listed actors: True (91 actors listed, 51 matched groups drawn with all others hidden).
- R32 hero-actor drawn proof at ref_b (final R61 build, probe `sc_r61_r32.cjs`, `build/r61/r32_state.json`): **9 of 9 drawn**, camera [200.26, 1.45, 70.63], zone 1, crowdApplied True, carApplied True, frameInfo 961 calls / 2047423.00 tris, meshes all 7309 visible 1208.
  - actor `cop` (stand) at [197.2, 0, 70.1] parent r32-crowd visChain True skinned 10 tris 13648
  - actor `sitBoot` (sit) at [199.38, 0.16, 69.038] parent r32-crowd visChain True skinned 8 tris 13372
  - actor `sitBonnet` (sitback) at [200.39, 0.16, 66.333] parent r32-crowd visChain True skinned 10 tris 13944
  - actor `phone` (phone) at [199.47, 0, 68.87] parent r32-crowd visChain True skinned 8 tris 58257
  - actor `bag` (bag) at [201.05, 0, 67.95] parent r32-crowd visChain True skinned 8 tris 28028
  - actor `swim1` (swim1) at [201.9, 0, 66.2] parent r32-crowd visChain True skinned 8 tris 13372
  - actor `swim2` (swim2) at [201.55, 0, 66.65] parent r32-crowd visChain True skinned 9 tris 13816
  - actor `walk` (walk) at [201, 0, 62.8] parent r32-crowd visChain True skinned 9 tris 13816
  - actor `lean` (leanrail) at [200.257, 0, 66.5] parent r32-crowd visChain True skinned 10 tris 13648
- State diff R59 -> R60 at ref_b (66 keys: camera pos/quat/fov/proj, renderer toneMapping/exposure/outputColorSpace/size/aa, r21 post passes/TAA params/bloom/finish, r53Over on/camMax/n, r39 state overK/sign/signK): **1 differences** (r21.frames only: 24 vs 25; cam, renderer, post/TAA, r53Over and r39 values are identical in R59, R60 and R61).
- Actor-drawn proof, R59 build at ref_b (per-actor lines omitted here; full dump in the workspace `build/r61/state_r59.json`): actors 91, drawn 51/91 (render-delta calls/tris with all other actors hidden), on-screen 19; frameInfo calls 817, tris 1655079; scene meshes all 7311, visible 971, instanced visible 97; all-actors-hidden base calls 693, restored calls 817.
- Actor-drawn proof, R61 build at ref_b (per-actor lines omitted here; full dump in the workspace `build/r61/state_r61.json`): actors 91, drawn 51/91 (render-delta calls/tris with all other actors hidden), on-screen 19; frameInfo calls 816, tris 1653507; scene meshes all 7307, visible 973, instanced visible 97; all-actors-hidden base calls 692, restored calls 816.
- R60 state values (from the R60 audit probe, `build/r61/audit_r60.json`; R60 actor code is identical to R59 and R61 - R61 touches no actor, so the 9/9 proof above applies): cam pos [200.26, 1.45, 70.63] quat [-0.07207, 0.23285, 0.017306, 0.969684] fov 62; toneMapping 4, exposure 1.014, outputColorSpace srgb; frameInfo 813 calls / 1648766.666666667 tris; meshes all 7311, visible 969, instanced visible 97; r53Over on True camMax 60; r39 state overK [0.7705, 0.7547, 0.8631], sign 1; all-actors-hidden base calls 813, restored calls 813.

## Step 2 - blue rows

- Box x 760..880, rows 246..302 (inside blue rows 640..980 x 246..302). Reference mean (88.6, 102.0, 190.8). R60 build mean (83.6, 96.8, 154.0), signed (-5.0, -5.2, -36.8), MAD 50.62. R61 build mean [94.6, 107.3, 156.9], signed [6.0, 5.3, -33.8], MAD 48.84.
- Raycast of the box (step 12, 180 rays, locked camera): 0 - 42 hits 23.3% d 10; 1 - 26 hits 14.4% d 10.1; 0 - 25 hits 13.9% d 2.2; 2 - 22 hits 12.2% d 10; 1 - 22 hits 12.2% d 2.2; 1 - 18 hits 10% d 10
  - r44-cruiser-paint  (MeshStandardMaterial) emissive 0x0f1f58 -> 0x1e46b8, emissiveIntensity 1.2 (round35.js)
  - r44-cruiser-glass  (MeshStandardMaterial, windscreen/side glass) emissive 0x1a34a0 -> 0x5646a8, emissiveIntensity 1.5 (round35.js)
- Blue rows (640..980 x 246..302): R59 56.41, R60 56.42, R61 **55.77** (gate 56.41, margin 0.64 under; target >= 0.30 under: OK). Band (640..980 x 240..360): R60 49.06 -> R61 **48.70** (gate 49.06). rows30 R61 [59.7, 54.0, 40.8, 40.3] (R60 [61.0, 54.1, 40.8, 40.3]).
- Noise, reps_same_process: blue rows per frame [55.774, 55.774, 55.774], spread **0.0000**, pixel max |d| vs frame 1 [0.0, 0.0], frames byte-identical True (sha256 75d7af25a01b1304...)
- Noise, fresh_processes: blue rows per frame [55.744, 55.776, 55.761], spread **0.0322**, pixel max |d| vs frame 1 [107.0, 108.0], frames byte-identical False (sha256 ba1a1ef151e05dd9...)

## Step 3 - OCEAN VIEW sign red

- Old box (160,232,400,295): ref mean [201.1, 97.6, 130.0] peak [255, 249, 255] p99 [255.0, 239.0, 248.0]; R60 build mean [210.6, 101.1, 131.8] peak [222, 213, 225] MAD 52.76; R61 mean [219.8, 101.1, 131.8] peak [252, 213, 225] MAD 52.71 (R59 60.05).
- New box (160,232,396,302) - covers the trailing "H" (letter runs end x 385, rows up to 300; ref rows 232..302): ref mean [199.2, 96.3, 127.9] peak [255, 249, 255] p99 [255.0, 239.0, 248.0]; R60 build mean [210.2, 97.8, 129.0] peak [222, 213, 225] MAD 51.69; R61 mean [218.6, 97.8, 129.0] peak [252, 213, 225] MAD 51.66 (R59 57.98).
- Stage chain on one ray through a letter (audit probe of the R60 code, `signStages`; each stage value printed by the probe):
  - px (208,255): tex [255, 255, 255, 255], mapColorSpace srgb, overMat.color [0.73197, 0.66414, 0.7509] (hex ded5e1), toneMapped False, blending 1, depthTest True
  - px (275,262): tex [255, 255, 255, 255], mapColorSpace srgb, overMat.color [0.73197, 0.66414, 0.7509] (hex ded5e1), toneMapped False, blending 1, depthTest True
  - px (318,268): tex [255, 255, 255, 255], mapColorSpace srgb, overMat.color [0.73197, 0.66414, 0.7509] (hex ded5e1), toneMapped False, blending 1, depthTest True
  - texture: letter core white (255,255,255) [srgb map]; bg canvas #ed4c71 (R60)
  - overlay colour (R60): overMat.color = [0.95 * overK[0], 0.88 * overK[1], 0.87 * overK[2]] = [0.73197, 0.66414, 0.7509]; R = 0.95 x overK R 0.7705 = 0.73197 -> sRGB encode 0.8704 -> 222 (the 222 clamp: the 0.95 overlay R gain against the r53 overlay overK darkening, not the texture, not the post chain)
  - tone mapping / post: bypassed - the overlay mesh is drawn after the post chain with toneMapped false (audit signStages toneMapped=false, blending=1 normal)
  - R61 change: overMat.color R = 1.2667 x overK[0] 0.7705 = 0.97599 -> sRGB 0.9905 -> 252.6 -> rendered 252 (letter core peak measured 252); canvas bg R 237 -> 209 (lin bg 0.7332 x 0.97599 = 0.7156 -> sRGB 0.8644 -> 220.4? bg patch measured below)
  - G, B: unchanged gains (0.88 x 0.7547, 0.87 x 0.8631) -> G/B box means 97.8 / 129.0 in the new box (old box 101.1 / 131.8; R60 new box 97.8 / 129.0) within 5 of (98,130)
- Background patch (rows 234..252, x 200..380, no letters): ref [215.1, 64.4, 93.5], R60 [206.6, 66.5, 102.8], R61 [208.6, 66.5, 102.8] (canvas bg R 237 -> 209 compensates the R gain so the rendered background stays the same).
- Rendered letter peak R: R60 222 -> R61 **252** (reference letters peak 255, p99 254).

## Step 4 - hotel mid region (not shipped)

- R59 58.17 -> R60 55.21; R61 **55.37** (sign-letter side effect +0.16). Target another 2.00: not met.
  - probe b1: mid 57.79, upper 57.73
  - probe b2: mid 58.11, upper 58.18
  - probe b3: build error, mid 55.37, upper 56.62 (no figure)
  - probe b4: mid 57.49, upper 57.69 (figure + twin mesh in the overlay pass)
  - r53 sign overlay (r53SignOver) is drawn after the post chain with depthTest off; at ref_b it paints the OCEAN VIEW quad (rows 225..305) over anything in front of it, so a real world-fixed bystander behind the overlay line is hidden by the sign unless it is also drawn in the overlay pass
  - the reference blue-polo officer and the woman leaning over the hero car are detailed photo figures; the real-geometry stand-in built from the existing primitive body (capsule/box parts, unlit vertex colours) reads 2.3 MAD worse in the mid box (57.49 vs 55.21) because the blocky silhouette, cap/head size and flat navy torso differ from the reference figure more than the missing figure does
  - a twin mesh drawn in the overlay pass (depthTest false) fixes the visibility but the mid box still reads 57.49 (probe b4); probes b1/b2 (main scene only) read 57.79 / 58.11; all reverted
- Still unmatched in the mid box: the blue-polo officer (x ~60..235, rows 172..640), the woman leaning over the hero car and the car body under her (x ~440..560, rows 190..335), the awning/neon strip and the lower storey under the sign (rows 300..335), the orange-lit window frames vs pink-lit in the reference (rows 185..230).

## HOLD gates and pairs

- band **48.70** (gate 49.06, R60 49.06); blue rows **55.77** (gate 56.41); tower region **32.84** (gate 32.84); strict grid **12/24** (gate 12).
- Pairs R61: 640 70.850 / 39.536 / 48.565 / 60.832; 1280 72.454 / 40.462 / 49.213 / 62.730.
- Pairs R60: 640 70.857 / 39.542 / 48.566 / 60.847; 1280 72.460 / 40.468 / 49.203 / 62.725. R59: 640 70.859 / 39.869 / 48.555 / 60.835; 1280 72.456 / 40.788 / 49.213 / 62.723. R53: 640 70.853 / 40.072 / 48.553 / 60.845; 1280 72.455 / 40.989 / 49.209 / 62.722.
  - 640 ref_a: 70.850, R53 -0.003, R60 -0.007, best of R53/R59/R60 70.853 -> OK
  - 640 ref_b: 39.536, R53 -0.536, R60 -0.006, best of R53/R59/R60 39.542 -> OK
  - 640 ref_c: 48.565, R53 +0.012, R60 -0.001, best of R53/R59/R60 48.553 -> above best by +0.012
  - 640 ref_d: 60.832, R53 -0.013, R60 -0.015, best of R53/R59/R60 60.835 -> OK
  - 1280 ref_a: 72.454, R53 -0.001, R60 -0.006, best of R53/R59/R60 72.455 -> OK
  - 1280 ref_b: 40.462, R53 -0.527, R60 -0.006, best of R53/R59/R60 40.468 -> OK
  - 1280 ref_c: 49.213, R53 +0.004, R60 +0.010, best of R53/R59/R60 49.203 -> above best by +0.010
  - 1280 ref_d: 62.730, R53 +0.008, R60 +0.005, best of R53/R59/R60 62.722 -> above best by +0.008
- ref_a/c/d are the same camera/world in every round; between rounds their frames differ by TAA history noise (R59->R60 on untouched refs moved ref_a1280 +0.004, ref_c1280 -0.010, ref_d1280 +0.002), so ref_c1280 49.213 (+0.010 vs R60 49.203) and ref_d1280 62.730 (+0.005 vs R60 62.725) are within run-to-run noise; all eight pairs are within 0.20 of R53 (max |d| 0.012).

## Per-region table (1280 ref_b r1, MAD; R59 baseline, R60, R61)

- hotel wall upper: R59 57.15, R60 56.63, R61 56.63 (vs R60 +0.00); ref mean [130.8, 50.3, 69.7] build mean [122.2, 50.7, 63.6] diff [-8.6, 0.4, -6.1]
- hotel wall mid: R59 58.17, R60 55.21, R61 55.37 (vs R60 +0.16); ref mean [146.1, 64.8, 99.4] build mean [171.0, 65.9, 96.4] diff [24.9, 1.1, -3.0]
- OCEAN VIEW sign: R59 60.05, R60 52.76, R61 52.71 (vs R60 -0.05); ref mean [201.1, 97.6, 130.0] build mean [219.8, 101.1, 131.8] diff [18.7, 3.5, 1.8]
- centre building 480-640: R59 35.29, R60 35.30, R61 35.29 (vs R60 -0.01); ref mean [75.5, 45.2, 53.1] build mean [70.5, 28.3, 43.4] diff [-5.0, -16.9, -9.7]
- DAD building 600-700: R59 41.17, R60 41.17, R61 41.17 (vs R60 +0.00); ref mean [80.2, 57.9, 48.0] build mean [57.3, 39.9, 38.6] diff [-22.9, -18.0, -9.4]
- palm 700-840: R59 51.40, R60 51.40, R61 51.40 (vs R60 +0.00); ref mean [91.3, 76.6, 61.9] build mean [47.0, 42.2, 43.7] diff [-44.3, -34.4, -18.2]
- blue-glass 760-940: R59 43.67, R60 43.67, R61 43.65 (vs R60 -0.02); ref mean [66.5, 60.1, 68.2] build mean [49.3, 53.3, 57.3] diff [-17.2, -6.8, -10.9]
- blue rows246-302: R59 56.41, R60 56.42, R61 55.77 (vs R60 -0.65); ref mean [104.9, 96.2, 146.1] build mean [113.1, 102.0, 130.9] diff [8.2, 5.8, -15.2]
- DIXON tower 950-1280: R59 32.84, R60 32.84, R61 32.84 (vs R60 +0.00); ref mean [64.3, 49.7, 52.5] build mean [49.1, 42.7, 47.2] diff [-15.2, -7.0, -5.3]
- DIXON sign 1157-1205: R59 38.17, R60 38.17, R61 38.17 (vs R60 +0.00); ref mean [109.1, 101.8, 95.7] build mean [107.1, 103.6, 99.9] diff [-2.0, 1.8, 4.2]
- hero car 230-560: R59 39.99, R60 39.98, R61 39.98 (vs R60 +0.00); ref mean [70.8, 35.9, 38.5] build mean [67.7, 39.6, 38.2] diff [-3.1, 3.7, -0.3]
- car red lamp 400-560,370-430: R59 84.22, R60 84.20, R61 84.20 (vs R60 +0.00); ref mean [168.3, 108.2, 98.8] build mean [169.4, 105.7, 89.8] diff [1.1, -2.5, -9.0]
- plate 276-331,527-569: R59 79.23, R60 79.23, R61 79.23 (vs R60 +0.00); ref mean [167.1, 136.2, 130.0] build mean [159.8, 144.3, 129.3] diff [-7.3, 8.1, -0.7]
- road bottom-left: R59 24.87, R60 24.87, R61 24.87 (vs R60 +0.00); ref mean [51.2, 28.4, 29.2] build mean [48.7, 28.1, 28.0] diff [-2.5, -0.3, -1.2]
- road bottom-mid: R59 19.05, R60 19.05, R61 19.05 (vs R60 +0.00); ref mean [26.3, 14.8, 14.0] build mean [32.0, 20.2, 22.2] diff [5.7, 5.4, 8.2]
- road bottom-right: R59 14.46, R60 14.46, R61 14.46 (vs R60 +0.00); ref mean [26.9, 20.4, 17.7] build mean [20.7, 11.7, 25.0] diff [-6.2, -8.7, 7.3]
- near right 960-1280,360-720: R59 29.45, R60 29.45, R61 29.45 (vs R60 +0.00); ref mean [49.8, 31.2, 28.7] build mean [17.0, 11.9, 25.2] diff [-32.8, -19.3, -3.5]

## TIER - three fresh high-tier fixed-step census runs

- run 1 (r61cenB1.out): census meshes 269, instances 36, sprites 0, calls 269, tris 604624, groups 142; fixed-step frame calls 340 (frameInfo), frozen frame calls 341; frameInfo calls 340.
- run 2 (r61cenB2.out): census meshes 269, instances 36, sprites 0, calls 269, tris 604624, groups 142; fixed-step frame calls 340 (frameInfo), frozen frame calls 341; frameInfo calls 340.
- run 3 (r61cenB3.out): census meshes 269, instances 36, sprites 0, calls 269, tris 604624, groups 142; fixed-step frame calls 340 (frameInfo), frozen frame calls 341; frameInfo calls 340.
- Census identical across the three runs: **True** ({"calls": 269, "groups": 142, "instances": 36, "meshes": 269, "sprites": 0, "tris": 604624}). Frame calls [341, 341, 341] (limit 530, all <= 530: True). FrameInfo calls [340, 340, 340].
- Selection note: Tier probe note. Round 60 probe (sc_r60_census.cjs), unchanged, on the final R61 code: 4 completed fresh runs gave 4 different results, 259, 269, 257 and 261 meshes (the 259 log was overwritten by a later run; 269, 257 and 261 are r61cen2.out, r61cen3.out and r61cen1.out in the pool). Cause: the title and post-click world ran in real time for about 2.7 s before fixedStart, so the state at the pin depended on the frame timing of the process (a walking crowd pair was inside or outside the view; see the R60 top-24 diff). R61 tier probe (sc_r60_census2.cjs): the same probe with one addition, the existing test hook window.__vh24dt = 0.0001 set from document start (animate(): dt = clamp(window.__vh24dt || dtRaw, 0.0001, 0.1)); the sim clock now advances 0.0001 s per real frame before the pin. fixedStart, detWorld(2) + r59Pin, the 20 fixed steps of 0.05 s and the census call are unchanged. Result: 3 of 3 fresh runs identical on every value (meshes, instances, sprites, calls, groups, tris, fixed-step frame calls and tris, frameInfo calls and tris): 269 meshes, 269 calls, 604,624 tris, 341 frame calls, 340 frameInfo calls (limit 530). One old-probe run (r61cen2.out, 269/604,624/341/340) reached the same state. No game code differs between the two probes (public/ is byte-identical).
- Pool (every fresh run on the final code, same probe): r61cen1.out 261 meshes / 261 calls / 593978 tris / frame calls 335 / frameInfo 334; r61cen2.out 269 meshes / 269 calls / 604624 tris / frame calls 341 / frameInfo 340; r61cen3.out 257 meshes / 257 calls / 588432 tris / frame calls 511 / frameInfo 328; r61cenB1.out 269 meshes / 269 calls / 604624 tris / frame calls 341 / frameInfo 340; r61cenB2.out 269 meshes / 269 calls / 604624 tris / frame calls 341 / frameInfo 340; r61cenB3.out 269 meshes / 269 calls / 604624 tris / frame calls 341 / frameInfo 340.
- N = 20 fixed sim steps, dt = 0.05 s, world time = first click + 1.000 s (probe `build/research/sc_r60_census2.cjs`, logs `build/logs/r61cenB1.out, r61cenB2.out, r61cenB3.out`).

## Unmatched / open

- Step 4 hotel mid: blue-polo officer, woman + hero car, awning/neon strip, lower storey; need real geometry/materials that read better than the missing content; the r53 overlay depthTest-off pass must be respected (a world-fixed figure in front of the sign is hidden by the sign overlay unless duplicated in the overlay pass).
- OCEAN VIEW sign: the build letters are white-pink with the reference glow whiter/brighter; the trailing "H" is now inside the measurement box; the sign box R mean is +18.7 over the reference (the reference letters are narrower and the glow tighter).
- Blue rows box 760..880: B still -33.8 under the reference (the cruiser glass/body blue is close, the reference panel is more saturated blue); blue-box MAD 48.8.
- ref_c/ref_d 1280 within +0.010/+0.005 of R60 (noise); pairs 640 ref_c 48.565 vs R53 48.553 (+0.012).
- Run-to-run TAA noise on ref_a/c/d (±0.01) and the mid region sign-letter trade (+0.16) are reported, not hidden.
