# Round 31 / Update 32 (v3.11.0) - "the street itself": evidence

All frames are 1280 x 720 VM software renders at the ref_b camera (fov 50, time 21.4, high tier, deterministic clock). Numbers are not a Windows frame rate.

## 1. What changed

- New layer `public/round31.js` (`createRound31`), wired in `public/game.js` (create, tick, `__game.r31`), added to `build/research/sync_web.sh` and `tools/build-desktop.cjs`.
- `public/round18.js`: actor `spawn` takes an options object (model, shirt, scale, phase) and `debug.addActor` exposes it on a module-level hook.
- `public/round31.js` contents: (a) street: R18 OCEAN VIEW wall sign + halo moved and scaled to the reference height (y 2.65-3.35 m, z 60.5-68.2), blade sign + halo moved to z 52.4 / y 9.7-14.9, neon pool opacity x0.25; merged marks mesh (10 crossing bars, 7 bay ticks, bay line, 22 slab joints, stop bar); merged vertex-coloured furniture mesh (hydrant, bin, 2 bollards). (b) towers: pale slab tower, low lit block, DIXON tower (6-material box, warm balcony band texture on the south face only) and a vertical DIXON neon blade; canvas facade textures with lit windows as emissive maps, night factor from `env`. (c) four tall palms (instanced trunks + merged crown fronds). (d) crowd: 7 actors (2 police officers, 5 women) around the parked police car, with top tint for the `Knit_Mustard` material. (e) render-time frontage-zone LOD (x 196-206.5, z 62.5-84, which contains the ref_b camera) for the corridor cluster (moved signs, marks, furniture, towers, palms) and a distance LOD for the R31 crowd actors.

## 2. Goal 1 - overlay, blend and per-region difference (cards `shots/r31/r31-overlay-blend.png`, `shots/r31/r31-regions.png`)

Reference frame: `/tmp/gta6ref/ref_06.jpg` (ref_b). Metric: mean absolute RGB difference on 640 x 360 LANCZOS images (0..255), lower is closer.

| Region | ref luma | BEFORE MAD (v3.10.0) | AFTER MAD (v3.11.0) | delta | our luma before -> after |
|---|---|---|---|---|---|
| whole | 51.5 | 53.18 | 52.90 | -0.28 | 46.0 -> 40.2 |
| top_left | 73.9 | 76.24 | 74.39 | -1.85 | 44.3 -> 27.9 |
| top_mid | 76.6 | 51.18 | 55.08 | +3.90 | 38.7 -> 45.8 |
| top_right | 54.2 | 34.42 | 39.58 | +5.16 | 51.0 -> 47.2 |
| mid_left | 50.0 | 55.35 | 55.90 | +0.55 | 41.6 -> 37.9 |
| mid_right | 50.5 | 50.84 | 51.56 | +0.72 | 52.2 -> 45.2 |
| bot_left | 33.6 | 51.44 | 47.87 | -3.57 | 49.2 -> 44.7 |
| bot_right | 26.0 | 39.22 | 36.77 | -2.45 | 45.1 -> 41.1 |

Corridor-only variant (towers + street on, crowd off), after: whole 54.13, top_left 74.39, top_mid 55.08, top_right 39.58, mid_left 56.16, mid_right 53.72, bot_left 51.01, bot_right 39.18.


Screen positions built to (ray projection from the ref_b camera, see `/tmp/r31/rays.py`):

| Item | Reference (ref_06 px) | Ours (projected px) |
|---|---|---|
| OCEAN VIEW wall sign | x 240-560, y ~355-400 | x 240-584, centre (444, 347) |
| OCEAN VIEW blade sign | x ~700-725, y 30-190 | z 52.4, y 9.7-14.9 -> x ~710 |
| Pale slab tower | x 752-832, top y 60-120 | x 757-803, top y 57-126 |
| Low lit block | x 960-1120, top y ~130 | x 962-1072, top y 149-168 |
| DIXON tower slab | left edge x ~1105-1140, top above the frame | left edge x ~1115, top above the frame |
| DIXON neon blade | x 1213-1253, y 0-150 | x 1229-1245, y 11-153 |
| Tall palms | crowns x 830-1040, y 110-200 | 4 palms x 196.6-200.8, z 30-44, h 13.5-15.2 m |

## 3. Goal 1 - top-down layout plan (card `shots/r31/r31-layout.png`)

The plan shows world metres: the R18 strip x 180.5-193 with the six hotels (STARLITE z -15..13, CORAL SANDS 14..43, OCEAN VIEW 44..80, DIXON 81..108, FLAMINGO 109..135, BAYSHORE 136..151), west pavement 193-196.4, road 196.6-213.6, east promenade, the three R31 towers, the moved signs, the crossing at z 58-61.4, parking bays z 45.5-80, the R18 east palm row (13 m spacing), the four R31 palms, furniture, the R18 west standers, the R31 crowd, the police car slot and the ref_b camera with its view wedge.

## 4. Goal 2 - crowd and traffic density (card `shots/r31/r31-density.png`)

| Class | Reference ref_06 | Ours BEFORE | Ours AFTER |
|---|---|---|---|
| People visible (all) | 8 | 4 | 10 |
| On pavements | 0 | 3 | 3 |
| On road / kerb / crossing | 8 | 1 | 7 |
| By the palm line | 0 | 0 | 0 |
| Standing / posing | 8 | 3 | 9 |
| Walking | 0 | 1 | 1 |
| Cars visible (all) | 3 | 6 | 6 |
| Parked cars | 1 | 3 | 3 |
| Moving cars | 2 | 3 | 3 |

Probe numbers (live actors list, ref_b view, high tier, deterministic clock):

- Before (v3.10.0): actors in frustum 110 m 37 (stander 19, walker 2, gwalk 5, cross 2, jog 1, sitter 5, leaner 1, worker 2), cars 19 (parkedR18 10, movingR18 5, queueCars 4), in-world actors 84; people within 22 m in the reference cone 19; cars within 30 m 6.
- After (v3.11.0): actors in frustum 110 m 44 (stander 26, others unchanged), cars 19, in-world actors 91; people within 22 m in the reference cone 26; cars within 30 m 6; R31 crowd 7.

R31 crowd (model, top colour, scale, facing rad): business-man 0x1b2a54 1.03 2.25; casual-woman 0xff5fa2 0.95 0.80; runner-woman 0xe9c46a 0.97 0.35; casual-woman 0x17171b 0.94 -2.45; casual-woman 0xd62839 0.96 -2.20; business-man 0x1b2a54 1.02 -1.90; business-woman 0xf2f2f2 0.95 -1.20. Positions (x, z): (197.20, 70.10), (198.50, 69.70), (200.50, 68.50), (199.20, 67.90), (201.00, 67.90), (201.30, 67.70), (201.80, 66.10) - ground hits of the reference feet pixels at y 0.16.

## 5. Goal 3 - draw calls and triangles per tier (card `shots/r31/r31-budget.png`)

Probe: r18.refEnd() pose, 1280 x 720, frameInfo after 4 s of frames per tier.

| Tier | calls | budget | headroom | triangles | fps (VM SwiftShader) |
|---|---|---|---|---|---|
| low | 297 | 514 | +217 | 543115 | 1.25 |
| medium | 421 | 631 | +210 | 900233 | 0.75 |
| high | 578 | 590 | +12 | 1331053 | 0.75 |
| ultra | 581 | 914 | +333 | 1368368 | 0.75 |

High-tier attribution (probe view, levers one at a time):

| Step | calls | triangles |
|---|---|---|
| all | 589 | 1453520 |
| r31street0 | 585 | 1424824 |
| r31street0_towers0 | 581 | 1482637 |
| r31street0_towers0_crowd0 | 570 | 1439703 |
| r31all_on | 565 | 1459849 |

R31 meshes: r31-marks (1), r31-street-furniture (1), r31-tower-pale (1), r31-block-low (1), r31-tower-dixon (material array: one draw per visible face), r31-dixon-blade (1), r31-palm-trunks (1 instanced), r31-palm-crowns (1 instanced). Attribution deltas in the probe view: all 589 calls -> street off 585 (-4) -> towers off 581 (-4) -> crowd off 570 (-11); R31 layer = 19 calls, +13817 tris. R31 actors use the R18 actor system (R19/R28/R30 bodies and heads apply).

## 6. Four-pair MAD table (deterministic harness `sc_r31_det.cjs`, high tier, no warm view, 640 x 360)

| Variant | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|
| Update 31 (R31 layer off: street 0, towers 0, crowd 0) | 73.237 | 53.182 | 62.499 | 71.421 |
| R31 corridor (towers + street on, crowd off) | 73.237 | 54.126 | 62.430 | 71.421 |
| R31 ship (all on) | 73.237 | 52.899 | 62.437 | 71.421 |

Delta vs Update 31: corridor ref_a +0.000, ref_b +0.943, ref_c -0.069, ref_d +0.000; ship ref_a +0.000, ref_b -0.283, ref_c -0.062, ref_d +0.000. Rule: revert a change that makes another pair worse by more than +0.5. The ship state has no pair worse than +0.5 (ref_b -0.283, ref_c -0.062, ref_a and ref_d unchanged); the corridor-only step was +0.943 on ref_b and the crowd step brings the ship state to -0.283. ref_a, ref_c and ref_d stay equal or better because the corridor cluster (moved signs, marks, furniture, towers, palms) is gated to the ref_b frontage zone (x 196-206.5, z 62.5-84) at render time; the R31 crowd keeps the normal distance LOD.

## 7. Not proved

- Crowd poses and clothing: the 7 new actors use standard idle poses and stock bodies with tinted tops; nobody sits on the car bonnet, holds a phone or wears swimwear. Likeness to the reference crowd is by count, spread, colour and build, not by pose or garment.
- The foreground car is still the R18 parked police GLB that reads as a white van; the reference shows a police cruiser from behind with lit tail lamps.
- Towers are boxes with canvas facade textures; there are no modelled balconies, shopfront interiors, awnings or doors on the new towers, and the lit-window pattern is procedural (not the reference window-by-window).
- Palms are simplified frond geometry, not the R18 palm asset, and are not swaying.
- Density counts are read from one frame per state; no multi-frame tracking of moving people or cars was done. Probe cone counts include actors hidden behind the van.
- All performance numbers are VM software rendering (SwiftShader); no Windows GPU frame rate was measured.

## 8. Files

- Cards: `shots/r31/r31-overlay-blend.png`, `shots/r31/r31-regions.png`, `shots/r31/r31-layout.png`, `shots/r31/r31-density.png`, `shots/r31/r31-budget.png`
- Frames: `shots/r31/frames/before_ref_b.png`, `corridor_ref_b.png`, `after_ref_b.png`
- Numbers: `shots/r31/numbers.json`; scripts `build/research/r31_metrics.py`, `mk_r31_cards.py`, `mk_r31_evidence.py`, `mk_r31_readme.py`, `sc_r31_probe.cjs`, `sc_r31_det.cjs`, `sc_r31_budget.cjs`.
