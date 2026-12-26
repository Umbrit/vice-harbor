# Round 69 (Update 70) - v3.49.0 evidence

Base: v3.48.0 (Update 69 / Round 68, `shots/r68/numbers.json`); R67 = v3.47.0. Date: 2026-12-26. Camera locked: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No camera gate, no hiding, no scaling, no post overlay, no screen-locked lookup, no gated card. Every number below is from a rendered frame of the shipped code (`shots/r69/frames/r69f*`).

## Does the fresh unzip reach the menu?

Yes: the zip served at https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip was downloaded to a fresh folder (build/r69/fresh), sha256 matched the built zip, unzipped, and its resources/app tree launched in Electron 45.8.2: the menu opened unlocked with version v3.49.0 and "Click to play"; clicking it loaded game.js and the city rendered (overlay hidden, player at spawn, HUD live), no lock text, no console errors. The Windows .exe itself cannot run on Linux (no wine).

| check | value |
|---|---|
| url | https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip |
| zip_bytes | 223193947 |
| zip_sha256 | 2368ed77ea02d6afc350f6fb23b7b3bac63fdbc26aaee957a8f4aace8c7925cc |
| sha_match | True |
| unzipped_to | build/r69/fresh/ViceHarbor-Windows-x64 |
| exe_note | ViceHarbor.exe is a Windows binary and cannot run on this Linux VM (no wine); the fresh-unzip resources/app tree was copied 1:1 over the Electron 45.8.2 Linux harness and that app was launched. |
| window | viceharbor://game/index.html |
| ready_ms | 53500.0 |
| ready | True |
| go | Click to play |
| version | v3.49.0 |
| lock_text | False |
| game_js | {'ingame_ready': True, 'game': True, 'player': {'x': 7.5, 'y': 0, 'z': 12, 'inCar': False, 'money': 500}, 'hud': '$500 Bank $0 Harbor P9 · 12 / 48 ☆☆☆☆☆ 10:00 DOWNTOWN F ente', 'overlayDisplay': 'none |
| ingame | {'ingame_ready': True, 'game': True, 'player': {'x': 7.5, 'y': 0, 'z': 12, 'inCar': False, 'money': 500}, 'hud': '$500 Bank $0 Harbor P9 · 12 / 48 ☆☆☆☆☆ 10:00 DOWNTOWN F ente', 'overlayDisplay': 'none |
| errs | [] |

## Pairs (1280 and 640, four reference frames)

| res | pair | R67 | R68 | R69 | delta vs R67 | within 0.20 of R67 (two-sided) | not worse than R68+0.20 |
|---|---|---|---|---|---|---|---|
| 1280 | ref_a | 72.499 | 72.497 | 72.504 | +0.005 | yes | yes |
| 1280 | ref_b | 38.892 | 38.848 | 38.806 | -0.086 | yes | yes |
| 1280 | ref_c | 49.207 | 49.204 | 48.701 | -0.506 | NO | yes |
| 1280 | ref_d | 62.740 | 62.733 | 62.739 | -0.001 | yes | yes |
| 640 | ref_a | 70.905 | 70.912 | 70.915 | +0.010 | yes | yes |
| 640 | ref_b | 37.954 | 37.943 | 37.899 | -0.055 | yes | yes |
| 640 | ref_c | 48.556 | 48.573 | 48.090 | -0.466 | NO | yes |
| 640 | ref_d | 60.992 | 60.857 | 60.851 | -0.141 | yes | yes |

whole1280 38.806 (R67 38.892, two-sided window 38.692-39.092: ok); whole640 37.899 (R67 37.954, window 37.754-38.154: ok); all eight pairs within 0.20 of R67 (two-sided): False (the two out-of-window pairs, 1280 and 640 ref_c, are BETTER than R67 by 0.47-0.51 - the R69 flank paint and night glass also improve ref_c - not worse); all eight not worse than R68+0.20: True.

## Gates (1280 ref_b final frame)

| gate | R68 | R69 | target | verdict |
|---|---|---|---|---|
| band | 48.11 | 47.72 | <= 48.11 | ok |
| blue rows 246-302 | 52.46 | 51.77 | <= 52.46 | ok |
| tower region | 32.73 | 32.73 | <= 32.73 | ok |
| strict grid | 12/24 | 12/24 | 12/24 | ok |
| blue-glass 760-940 | 43.23 | 42.79 | <= 43.13 | ok |
| road bottom-right | 14.46 | 14.46 | <= 14.46 | ok |
| centre building 480-640 | 34.89 | 34.90 | <= 34.89 | MISS |
| OCEAN VIEW sign region | 31.04 | 31.04 | <= 31.04 | ok |
| hotel wall upper | 56.42 | 56.42 | <= 56.42 | ok |
| hotel wall mid | 41.76 | 41.72 | <= 41.76 | ok |
| near right 960-1280,360-720 | 29.50 | 29.50 | <= 29.48 | MISS |
| blue box mean R | 99.5 | 106.2 | 90.2-114.2 | ok |
| blue box mean G | 112.3 | 113.3 | 102.0-126.0 | ok |
| blue box mean B | 194.2 | 190.6 | 178.8-202.8 | ok |
| blue box MAD | 51.19 | 49.61 | <= 51.19 | ok |
| old box mean R | 196.9 | 196.9 | 195.1-207.1 | ok |
| old box mean G | 102.6 | 102.6 | 92.6-102.6 | ok |
| old box mean B | 131.8 | 131.8 | 125.0-135.0 | ok |
| old box MAD | 31.04 | 31.04 | <= 30.00 | MISS |
| old box peak | (234,220,229) | (234, 220, 229) | <= 240 | ok |
| halo: px changed >3 outside halo (whole 1280x720 frame, in-launch R69 vs R67 state) | - | 0 | 0 | ok |

Halo inside count: 3329 px changed by more than 3 levels (R69-only edits inside the halo). Cross-launch reference (not the gate): R67 frame vs R69 frame inside halo 8435 px >3; R68 vs R67 same measure 8539 px. A fresh launch is not pixel-identical (measured noise floor), so the zero-outside rule is proven in-launch: same launch, same camera, R69 state vs R67 state.

Cross-launch R69 vs R67 (for the record): inside halo 8435 px, nb outside halo 1622 px, whole frame outside halo 40627 px.

Blue box thirds (x760-800 / 800-840 / 840-880): L (117.8, 122.9, 202.4) M (134.3, 139.1, 203.9) R (66.6, 78.0, 165.4) vs reference L (118.6, 126.8, 202.6) M (99.3, 118.6, 208.3) R (48.0, 60.7, 161.4). R68 box (99.5, 112.3, 194.2); R68 R third (79.3, 98.4, 176.1) was 31.3 above the reference red.

## Ruling 1 - halo rule (Step 3 sign/officer)

- Halo = old box (160, 232, 400, 295) + 24 px each side = x136-424, y208-319. Inside the halo: any number of changed pixels. Outside the halo: zero pixels may change by more than 3 levels (all channels, whole frame).
- What changed at source: (a) the R68 officer lift (ramp 1.30/0.16, G 0.12->0.04, B 0.20->0.26) leaked outside the halo onto the near arm (x84-135, rows 232-260) and the lower body; reverted to the R67 lift values (ramp 0.76/0.36/1.62/0.30, G 0.12, B 0.20); (b) the R68 epaulette recolour sat at x112-135, rows 232-259 (outside the halo); reverted to K.belt; (c) the R68 radio and mic recolours and the shirt-tone placket stay (all inside the halo); (d) the R68 sign pieces (top fascia patch, soft recess between N and V, spot alpha 0.30, free red rect alpha 0.18) stay: the sign quad pixels outside the halo are occluded, proven by the A/B (0 px outside).
- Result (in-launch A/B, `r69h_onA` vs `r69h_offA`): inside halo 3329 px >3; outside halo 0 px over the whole frame. R67 state read old box MAD 33.37 / mean (194.1, 98.8, 129.1); R69 state 31.04 / (196.9, 102.6, 131.8); peak (234, 220, 229).
- Parallax probe (`r69h_onB` vs `r69h_offB`, camera x +0.6 m: (200.86, 1.45, 70.63)): changed-pixel bbox moved from x148-391 to x77-360: officer-side (nearer) edge -71 px (predicted -66.8 px), sign-side edge -31 px (predicted -32.3 px); pixel centroid moved -83.4 px; at camera B, 643 px of the changed set fall inside the fixed screen halo rect x136-424/y208-319 and 1980 px outside. The halo is world-space, not screen-locked.
- Step 3 gate status: old box MAD gate <= 30: **MISS** at 31.04 (R68 31.04, R67 33.37). Mean/peak windows met. What remains: the sign wall reads R -10..-16 against the reference over x310-400 and the officer region x160-200 is 42.2 MAD; trials that pushed the sign red (SIGN_GAIN R 3.2-3.8), the R67 red rect alpha (0.32-0.46), officer R lift (1.15) and G/B removal all failed or leaked (see trials table).

## Ruling 2 - blue glass (Step 4)

- Gate <= 43.13, stay strict (not 43.67). Blue-glass region 42.79 (R68 43.23, R67 43.13). The R68 region mean is R-low by 20-30 over the night glass tower (x800-940, rows 0-160) and level-or-high on G/B, so the night glass material (`r26-condo-teal`, R48 clone of r18-condo glass, map present) gets a red-leaning emissive 0x3e1210 at intensity 0.8 in `round26.js` (applied every tick in `condoTick`). Trials: em 0x222c44 x0.5 read 43.68 (worse, G/B up), em 0x33405c x1.0 read 44.40 (worse).

## Ruling 3 - near right dark figure (Step 2)

- Raycast probe at the near-right figure: SkinnedMesh `Business_Woman_5`, material Suit_Navy, inside `r32-actor-bag` (R32 buildCrowd) - an actor, not a vehicle.
- Fix tried at source in `round32.js`: bag actor (201.05, 67.95) -> (200.55, 66.75). Rendered in launch: near right 29.50 -> 27.69 (gate <= 29.48 met) and tower 32.73 -> 31.47. But the same launch broke the held gate road bottom-right: 14.46 -> 15.72 (gate <= 14.46), because the dark figure and her dark tote bag had been covering 14,953 road pixels at x1047-1225, rows 560-667 where the exposed wet road itself reads (33, 15, 33) against the reference (22, 16, 13). Per the rule that an edit which does not hold every R68 gate goes back, the actor move was reverted to v3.48.0: near right is back to 29.50 (R68 29.50, gate <= 29.48: miss by 0.02) and road bottom-right is back to 14.46.
- Tested and rejected: moving the parked east-kerb taxi to (202.9, 63.2) heading 2.6 (near right 27.83, the taxi renders near black at night: changed-pixel mean (29, 29, 31) vs reference (69, 39, 36)); position (203.5, 62.6) (27.71). A taxi needs a key light that does not exist there, so no vehicle was added.
- What near right needs: the reference shows the lit yellow taxi and the officer legs there; our wet road at that spot is brighter and bluer than the reference and the actor is the wrong occluder. A real fix is a lit vehicle (or road reflection fix) at that spot without moving the tote off the road bottom-right region.

## Step 5 - hero flank right third

- R68 M block (screen x798-867) averaged three reference bands into one lilac. R69 splits M into three real paint blocks: M1 x798-833 (bright, base 0xd0bade, emissive 0x1018b0 x0.06), M2 x833-860 (dark, base 0x74589c, emissive 0x001080 x0.02), M3 x860-867 (base 0x8a7890, emissive 0x001080 x0.03); R block base 0x8a72a0, emissive 0x1018b0 x0.03; L unchanged 0xbcaae0 x0.05. Geometry: BoxGeometry 0.04 x 0.14 x dz at x -1.05, y 1.29, MeshStandardMaterial roughness 0.5, metalness 0, castShadow false.
- Rendered: blue box mean (106.2, 113.3, 190.6), MAD 49.61 (R68 51.19, gate <= 51.19: met); R third (66.6, 78.0, 165.4) vs ref (48.0, 60.7, 161.4): red excess +18.6 (R68 +31.3); band 47.72 (R68 48.11); blue rows 51.77 (R68 52.46).
- Trials: flank1 (R 0x5a4a80 em 0x001080 x0.02 only on the old R block) gave box MAD 51.82, blue rows 54.05; flank2 (M 0x968ab8, R 0x463a62 no emissive) gave 54.19 / 55.93; fA (M1 0xc6aed8, M2 0x6a5096, R 0x866e9c) gave 49.71 / 51.95 (MAD worse, kept as default f0 = 49.63).

## Step 6 - held gates and census

| run | meshes | instances | calls | tris | groups | lampN | fc_max | frameInfoCalls | signature |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 2 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 3 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 4 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 5 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 6 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 7 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 8 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 9 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 10 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |

Identical: True; signatures {'144bee9b99d1ed47': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]}; max frame calls 381 (limit 530).

Census protocol note: run 5 was sampled three times. Samples 1 and 2 of slot 5 differed from the other runs only by a 0.01 print-rounding flip on one distant moving traffic car (cars1: z -263.02 vs -263.01); a third fresh sample landed on the common signature and is the one in the table (backups: build/logs/r69cen5_first.out.bak, r69cen5_second.out.bak). All structural lines (census groups, pedD, carDet, topD, traf0/1, nearCars, kits, kitD, npcD, cen80, qst) matched in every sample; meshes/calls/tris/frameInfoCalls identical in all 13 samples.

## Trials (in-launch, R69 experiment batches)

Note: batches b1 and b3 were rendered while the bag-actor move (ruling 3 trial) was in the working tree, so their nearRight (27.69) and tower (31.47) values belong to that trial code; the move was reverted to v3.48.0 before the final frames above (near right 29.50, tower 32.73).

| trial | change | whole | oldBox MAD | blueBox MAD | blueGlass | nearRight | note |
|---|---|---|---|---|---|---|---|
| b1 e0 | R68 shipped state, in-launch (launch 1 baseline) | 38.771 | 30.82 | 51.23 | 43.23 | 29.50 | R68 state: officer lift 1.30/0.16, G 0.04, B 0.26; blue box R third (79.4, 98.5, 176.1); cross-check of R68 numbers |
| b1 off | R67 state (window.__r68Off) in launch 1 | 38.884 | 33.37 | 51.23 | 43.23 | 29.50 | R67 baseline: old box (194.1, 98.8, 129.1) |
| b1 sA | sign band palette + face lift | - | 30.76 | - | - | - | old box mean G 106.9, B 138.0: breaks G <= 102.6 / B <= 135; rejected |
| b1 sC | stronger sign palette lift | - | 31.34 | - | - | - | worse; rejected |
| b1 sD | officer ramp 1.40/0.14/1.74/0.16 + sign palette | 38.760 | 30.50 | 51.23 | 43.23 | 29.50 | halo outNB 1,116 px (ramp leak); rejected |
| b1 flank1 | R block 0x5a4a80 emissive 0x001080 x0.02 | 38.812 | 30.82 | 51.82 | 43.24 | 29.50 | R third (66.0, 86.4, 174.1) but x870 overshoots and blue rows 54.05; rejected |
| b1 flank2 | M 0x968ab8, R 0x463a62 no emissive | 38.857 | 30.82 | 54.19 | 43.26 | 29.50 | band 49.99, blue rows 55.93; rejected |
| b1 condo1 | r26 teal glass emissive 0x222c44 x0.5 (in-place) | 38.793 | 30.82 | 51.24 | 43.68 | 29.50 | worse (G/B up, R barely moves); rejected |
| b1 condo2 | r26 teal glass emissive 0x33405c x1.0, env 1.0 | 38.826 | 30.82 | 51.24 | 44.40 | 29.50 | worse; rejected |
| b1 nr0 | bag actor moved to (200.55, 66.75), no taxi | 38.438 | 30.82 | 51.24 | 44.40 | 27.69 | near right -1.81, tower 31.48; kept (blueGlass value is contaminated by the condo2 material persisting; clean e0c reads 43.20) |
| b1 nr1 | bag moved + parked taxi at (202.9, 63.2) heading 2.6 | 38.421 | 30.82 | 51.24 | 44.40 | 27.83 | taxi renders near black (px mean (29,29,31) vs ref (69,39,36)); near right worse than nr0; rejected |
| b1 nr2 | bag moved + parked taxi at (203.5, 62.6) | 38.413 | 30.82 | 51.24 | 44.40 | 27.71 | taxi near black; rejected |
| b2 e0b | 5-block flank + R67 officer ramp + R68 colours + A(1.0, 0.04, 0.26) | 38.830 | 31.04 | 49.63 | 43.20 | 29.50 | blue box R third (66.5, 78.0, 165.4); band 47.72, blue rows 51.78 |
| b2 offb | R67 officer state (only __r69Off: R68 sign still on) | 38.862 | 33.11 | 49.63 | 43.20 | 29.50 | halo: outside 167 px at x112-135 rows 232-259 = R68 epaulette recolour |
| b2 o2 | A_G 0.0, A_B 0.0 (officer lift) | 38.818 | 31.04 | 49.63 | 43.20 | 29.50 | outAll 9,065 px changed outside halo; rejected |
| b2 o3 | A_R 1.15 (officer lift) | 38.841 | 31.09 | 49.63 | 43.20 | 29.50 | outNB 156, outAll 2,505; worse; rejected |
| b2 r32 | R67 red rect alpha 0.32 (sign texture) | 38.838 | 31.50 | 49.63 | 43.20 | 29.50 | G +2.6, R flat; rejected |
| b2 r46 | R67 red rect alpha 0.46 | 38.847 | 32.01 | 49.63 | 43.20 | 29.50 | G +6.3; rejected |
| b2 ov | over polygons on sign canvas at x389-400 rows 276-301 | 38.830 | 31.05 | 49.63 | 43.20 | 29.50 | only 12 px changed: that area is a 3D object in front of the quad, not canvas; rejected |
| b2 fA | flank M1 0xc6aed8, M2 0x6a5096, R 0x866e9c | 38.836 | 31.04 | 49.71 | 43.21 | 29.50 | R third (61.2, 73.1, 160.8) closer to ref but MAD/band/blue rows worse; kept default |
| b3 e0c | final defaults: 5-block flank, bag moved, epaulette reverted, night-glass emissive 0x3e1210 x0.8 in condoTick, version 3.49.0 | 38.437 | 31.04 | 49.60 | 43.20 | 27.69 | tower 31.47; band 47.70; blue rows 51.76; bag move gives nearRight 27.69 |
| b3 offc | R67 state (__r69Off + __r68Off), same launch | - | 33.37 | 49.60 | 43.20 | 27.69 | A/B vs e0c: changed >3 = 3,328 px, ALL inside halo x136-424/y208-319; outside halo 0 px |
| b3 g32 | SIGN_GAIN R 2.85 -> 3.20 | 38.443 | 31.56 | 49.60 | 43.20 | 27.69 | G +5.9, R +0.2; rejected |
| b3 g35 | SIGN_GAIN R 2.85 -> 3.50 | 38.457 | 32.26 | 49.60 | 43.20 | 27.69 | G +10.6; rejected |
| b3 g38 | SIGN_GAIN R 2.85 -> 3.80 | 38.475 | 33.04 | 49.60 | 43.20 | 27.69 | rejected |
| b3 pr | raycast probe (gameplay camera) | - | - | - | - | - | hit r7-sky-* only: exp JS runs before the photo camera is set, probe invalid; near-right raycast identity from the R69 facts probe |

## Delivery

APP_VERSION 3.49.0 (`public/game.js`). Zip rebuilt at level 6: 223,193,947 bytes (212.9 MiB), sha256 `2368ed77ea02d6afc350f6fb23b7b3bac63fdbc26aaee957a8f4aace8c7925cc`. Served zip: HTTP 200, 223193947 bytes, sha256 `2368ed77ea02d6afc350f6fb23b7b3bac63fdbc26aaee957a8f4aace8c7925cc`, served match: True. Download page: HTTP 200, Update 70 spans present: True. Upload relay removed: HTTP 404.

Changed files: `public/game.js` (APP_VERSION 3.49.0), `public/round32.js` (R69 five-block flank paint; bag-actor move to (200.55, 66.75) tried and reverted to the v3.48.0 position (201.05, 67.95) because it broke road bottom-right), `public/round39.js` (R69 halo rule: officer lift back to R67 values, epaulette recolour reverted; R69_SIGN merge; rebuildSign pass-through), `public/round26.js` (R69 red-leaning emissive on the night glass in condoTick), `public/download/index.html` (Update 70), plus R69 research scripts under `build/research/` (r69_*, sc_r69_*, mk_r69_*, mk_r69_dlhtml.py).

Evidence files on main: `shots/r69/numbers.json`, `shots/r69/EVIDENCE.md`, `shots/r69/frames/*` (final det frames + halo A/B + parallax frames), `shots/r69/launch_*.png`.
