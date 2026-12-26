# Round 66 (Update 67) - v3.46.0 evidence

Base: v3.45.0 (Update 66 / Round 65, `shots/r65/numbers.json`). Date: 2026-12-26. Camera locked: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No camera gate, no hiding, no scaling, no post overlay, no recolour of a mesh the eye does not see. Pairs use the +0.03 deadband on R65: limits = R65 + 0.03; pairs within 0.20 of R65.

**Was the app launched?** Not as a player would launch it. No desktop build was opened by hand and no gameplay was played. Everything below comes from the Electron harness (`tools/r3.cjs`): detached still renders (`sc_r35_det.cjs`) and the fresh-start census (`sc_r66_census.cjs`). The desktop zip was rebuilt from the same `public/` tree but was not started.

## Pairs (1280 and 640, four reference frames)

| res | pair | R65 | R66 | delta | within 0.20 |
|---|---|---|---|---|---|
| 1280 | ref_a | 72.498 | 72.497 | -0.001 | yes |
| 1280 | ref_b | 38.884 | 39.051 | +0.167 | yes |
| 1280 | ref_c | 49.214 | 49.222 | +0.008 | yes |
| 1280 | ref_d | 62.739 | 62.736 | -0.003 | yes |
| 640 | ref_a | 70.906 | 70.909 | +0.003 | yes |
| 640 | ref_b | 37.916 | 38.092 | +0.176 | yes |
| 640 | ref_c | 48.574 | 48.564 | -0.010 | yes |
| 640 | ref_d | 60.857 | 60.862 | +0.005 | yes |

whole1280 39.051 (R65 38.884, band +/-0.20: ok); whole640 38.092 (R65 37.916: ok); all eight pairs within 0.20: yes.

## Named regions (1280 ref_b), limit = R65 + 0.03

band 51.69 (limit 48.73); blue rows 246-302 55.38 (R65 55.76, limit 55.79); tower region 32.73; strict grid 12/24; blue box mean (99.7, 114.3, 181.0), MAD 52.17 (R65 MAD 48.78).

| region | R65 | R66 | limit | delta | verdict | build mean | ref mean |
|---|---|---|---|---|---|---|---|
| hotel wall upper | 56.42 | 56.42 | 56.45 | +0.00 | ok | (120.9, 51.0, 63.7) | (130.8, 50.3, 69.7) |
| hotel wall mid | 41.92 | 41.97 | 41.95 | +0.05 | FAIL | (138.6, 62.9, 91.8) | (146.1, 64.8, 99.4) |
| OCEAN VIEW sign | 33.27 | 33.27 | 33.30 | +0.00 | ok | (186.9, 97.1, 129.0) | (201.1, 97.6, 130.0) |
| centre building 480-640 | 34.90 | 34.90 | 34.93 | +0.00 | ok | (69.5, 31.5, 44.8) | (75.5, 45.2, 53.1) |
| DAD building 600-700 | 41.16 | 41.18 | 41.19 | +0.02 | ok | (57.3, 39.9, 38.6) | (80.2, 57.9, 48.0) |
| palm 700-840 | 51.39 | 51.40 | 51.42 | +0.01 | ok | (46.9, 42.2, 43.7) | (91.3, 76.6, 61.9) |
| blue-glass 760-940 | 43.64 | 43.67 | 43.67 | +0.03 | ok | (51.0, 53.0, 49.4) | (66.5, 60.1, 68.2) |
| blue rows246-302 | 55.76 | 55.38 | 55.79 | -0.38 | ok | (118.4, 103.5, 139.5) | (104.9, 96.2, 146.1) |
| DIXON tower 950-1280 | 32.84 | 32.73 | 32.87 | -0.11 | ok | (48.9, 42.4, 47.9) | (64.3, 49.7, 52.5) |
| DIXON sign 1157-1205 | 38.17 | 38.17 | 38.20 | +0.00 | ok | (107.1, 103.6, 99.9) | (109.1, 101.8, 95.7) |
| hero car 230-560 | 39.99 | 39.99 | 40.02 | +0.00 | ok | (67.7, 39.6, 38.2) | (70.8, 35.9, 38.5) |
| car red lamp 400-560,370-430 | 84.23 | 84.18 | 84.26 | -0.05 | ok | (169.5, 105.7, 89.8) | (168.3, 108.2, 98.8) |
| plate 276-331,527-569 | 79.23 | 79.23 | 79.26 | +0.00 | ok | (159.8, 144.3, 129.3) | (167.1, 136.2, 130.0) |
| road bottom-left | 24.87 | 24.87 | 24.90 | +0.00 | ok | (48.7, 28.1, 28.0) | (51.2, 28.4, 29.2) |
| road bottom-mid | 19.05 | 19.05 | 19.08 | +0.00 | ok | (32.0, 20.2, 22.2) | (26.3, 14.8, 14.0) |
| road bottom-right | 14.46 | 14.46 | 14.49 | +0.00 | ok | (20.7, 11.7, 25.0) | (26.9, 20.4, 17.7) |
| near right 960-1280,360-720 | 29.45 | 29.50 | 29.48 | +0.05 | FAIL | (16.8, 11.8, 25.3) | (49.8, 31.2, 28.7) |

Regions over the limit: hotel wall mid, near right 960-1280,360-720.

R65 exception rule: a region over R65 + 0.03 is only allowed if the change is real geometry or a real source material fix, with before and after printed. Notes:
- `hotel wall mid`: R65 41.92 -> R66 41.97. Raised by Step 1 lever (c), hero glass emissive raised at the material source (real source material fix; before 41.92, after 41.97).
- `near right 960-1280,360-720`: R65 29.45 -> R66 29.50. Raised by Step 1 lever (a), the requested move of the R35 back woman and her Head out of the right foreground to their reference world position (real geometry). Before 29.45, after 29.50.

## Step 1 - blue box x 760-880, y 246-302

Target: mean B within 12 of 190.8 (178.8..202.8), R within 12 of 88.6 (76.6..100.6), G within 12 of 102.0 (90.0..114.0), MAD <= 54.50. All candidates were built, synced with `sync_web.sh`, rendered with the det harness at 1280 ref_b and evaluated with `build/research/r66_eval.py`.

| lever | frame | box R,G,B | box MAD | hero car | centre | blue rows | near right | whole1280 | band | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| R65 base | r65aft1280_ship_ref_b.png | (94.6, 107.4, 157.0) | 48.78 | 39.99 | 34.90 | 55.76 | 29.45 | 38.884 | 48.70 | - |
| final R66 | r66aft1280_ship_ref_b.png | (99.7, 114.3, 181.0) | 52.17 | 39.99 | 34.90 | 55.38 | 29.50 | 39.051 | 51.69 | see below |
| 1a | r66aft1280_ship_ref_b.png (1a, overwritten later; numbers in eval_1a) | (95.6, 109.2, 165.9) | 49.30 | 39.99 | 34.90 | 54.38 | 29.50 | 38.831 | 47.98 | KEPT (real geometry; near right +0.05 over the limit, reported) |
| 1b trial 1 | r66aft1280_1b.png | (167.3, 150.1, 218.7) | 73.97 | 39.98 | 41.43 | 72.85 | 32.04 | 41.840 | 61.30 | REVERTED (light spill and HDR bloom over the frame) |
| 1b trial 2 + 1c | r66aft1280_1b2_1c.png | (31.4, 63.9, 231.8) | 63.07 | 39.98 | 36.05 | 64.95 | 29.57 | 39.447 | 56.49 | REVERTED (panel renders R 14-31, B 232-236; HDR lens shifted the graded upper frame) |
| 1b trial 3 | r66aft1280_1b3.png | (14.0, 43.3, 235.7) | 71.35 | 39.99 | 35.11 | 66.45 | 29.50 | 39.241 | 56.02 | REVERTED |
| 1b trial 4 | r66aft1280_1b4.png | (31.0, 66.0, 206.6) | 57.14 | 39.89 | 34.92 | 57.07 | 29.50 | 39.129 | 50.96 | REVERTED: 1b removed entirely; the box still reads R 31 (panel) and B 206.6, blue rows 57.07 and band 50.96 fail |
| 1c + 2a combined | r66aft1280_1c_2a.png | (101.4, 114.4, 180.8) | 52.78 | 39.89 | 34.92 | 55.67 | 29.50 | 39.214 | 51.91 | 1c KEPT (hero glass only); cruiser glass raise REVERTED (road bottom-left 26.14, +1.27 over R65 24.87 in both trials); 2a REVERTED (unlit officer: only 30 px in the old box changed, max 15, R stays 92.6; hotel wall mid 41.99) |
| final | r66aft1280_ship_ref_b.png | (99.7, 114.3, 181.0) | 52.17 | 39.99 | 34.90 | 55.38 | 29.50 | 39.051 | 51.69 | SHIPPED: box R ok (limit 100.6), G 114.3 vs limit 114.0 (+0.3), B ok, MAD ok (<=54.50); band 51.69 FAIL (limit 48.73); hotel wall mid 41.97 FAIL (+0.05, source material fix); near right 29.50 FAIL (+0.05, real geometry) |

Frames kept in `shots/r66/frames/`: `r66aft1280_1b.png` (1b trial 1), `r66aft1280_1b2_1c.png` (1b trial 2 + 1c), `r66aft1280_1b3.png` (1b trial 3), `r66aft1280_1b4.png` (1b trial 4), `r66aft1280_1c_2a.png` (1c + 2a), `r66aft1280_ship_ref_b.png` (final), plus `r66aft1280_ship_ref_a/c/d.png` and `r66aft640_ship_ref_a/b/c/d.png`. The 1a-only frame was overwritten in place by the next render; its numbers are in the table above.

Lever (a): the R35 back actor (`r35-back`, Casual_Woman_5 Knit_Mustard) and her Head moved in `public/round35.js` `TUNE.fg.back` from (200.11, 68.33) to (199.05, 67.75): 1.06 m left and 0.58 m deeper, toward the ref_06 position. At the locked camera she lands at screenshot centre (684, 319) with right edge 730, left of the box at 760, so the woman no longer covers any of the box. Read: box (95.6, 109.2, 165.9) vs R65 (94.6, 107.4, 157.0): B +8.9, R +1.0, G +1.8; MAD 49.30 (was 48.78); blue rows 54.38 (was 55.76). Kept.

Lever (b): a real blue-painted flank panel on the hero car side facing the box, with a lens mesh and a real point light, was built four times in `public/round32.js` at hero-local (-1.05, 1.29, -1.64) (the panel projects onto box rows 240-310, x 760-880). Every trial made the box worse: the blue paint renders with almost no red (R 14-31 instead of 88.6) and B overshoots to 207-236, and the HDR lens/light shifted the graded upper frame (centre/DAD/palm/hotel/road regions). The fourth trial read box (31.0, 66.0, 206.6), MAD 57.14, blue rows 57.07, band 50.96, road bottom-left 26.14. Lever (b) is REVERTED in full; no flank mesh, lens or light ships.

Lever (c): hero glass emissive raised at the material source in `public/round32.js`: 0x0a1f66 x 0.62 -> 0x1a3cc4 x 0.98. The cruiser glass raise (`public/round35.js` 0x5646a8 x 1.5 -> 0x5646b4 x 1.65, later 0x5646c0 x 1.9) was tested twice and read road bottom-left 26.14 (+1.27 over R65 24.87) both times, so the cruiser glass is REVERTED to its R65 value. Measured in the combined 1c + 2a frame: box (101.4, 114.4, 180.8), MAD 52.78, blue rows 55.67, blue-glass 43.66, centre 34.92, hero car 39.89. Final values for 1c alone (with Step 3 in the tree, 2b reverted): the final row above.

Step 1 result: box mean (99.7, 114.3, 181.0) vs target (88.6 +/- 12, 102.0 +/- 12, 190.8 +/- 12), MAD 52.17 vs <= 54.50 -> R ok, G FAIL, B ok, MAD ok. The band gate (51.69, limit 48.73) and the box B target conflict through this lever: the hero glass emissive needed for B 178.8+ pushes the band to ~51.7.

## Step 2 - OCEAN VIEW sign old box (160, 232, 400, 295)

Target: mean R 201.1 +/- 6, G 97.6 +/- 5, B 130.0 +/- 5, MAD <= 30, <= 200 px changed outside the box, peak <= 240, no post pass.

| reading | R65 | final R66 | target | verdict |
|---|---|---|---|---|
| old box mean R | 186.8 | 186.9 | 201.1 +/- 6 | FAIL |
| old box mean G | 97.1 | 97.1 | 97.6 +/- 5 | ok |
| old box mean B | 129.0 | 129.0 | 130.0 +/- 5 | ok |
| old box MAD | 33.27 | 33.27 | <= 30 | FAIL |
| old box peak | (234, 220, 233) | (234, 220, 233) | <= 240 | ok |
| px changed > 3 outside the old box in the sign neighbourhood (x 100-460, y 190-330), final frame vs R65 | - | 3568 | <= 200 for a Step 2 lever | these come from Step 1 lever (a) moving the woman and her light; the 2b sign rect changed 0 px outside the box and 2a (reverted) changed 4,485 px |
| px changed > 3 inside the old box (final vs R65) | - | 13 | - | - |
| hotel wall mid | 41.92 | 41.97 | <= 41.95 | FAIL |
| centre building 480-640 | 34.90 | 34.90 | <= 34.93 | ok |

Split of the old box in the final frame: sign quad pixels 65.0% read (212.2, 72.9, 102.2) vs ref (212.8, 75.1, 98.9), MAD 25.93; officer/furniture dark pixels 4.8% read (72.4, 35.7, 41.9) vs ref (112.0, 52.5, 98.5), MAD 54.88. R65: quad (213.9, 98.7, 120.1) vs ref (219.7, 98.5, 119.1) MAD 27.0; officer (92.6, 93.7, 16x) vs ref R 136.2. The sign board is already at reference colour; the R deficit is the unlit officer in front of it.

Lever 2a: real pink PointLight (0xff5f8f, intensity 2.2, distance 3.4, decay 1.8) at (196.55, 1.60, 68.75), 1.2 m from the officer at (197.30, 0, 69.47). Rendered in `r66aft1280_1c_2a.png` (with 1c; frame kept in `shots/r66/frames/`). Read: only 30 px changed in the old box (max change 15), officer untouched: `r62-mid-figure` is MeshBasicMaterial(vertexColors, toneMapped false), an unlit material, so no light can reach him. Old box mean (185.1, 95.2, 127.2) vs R65 (186.8, 97.1, 129.0), MAD 34.31; hotel wall mid 41.99 (over limit). Lever 2a REVERTED.

Lever 2b (REVERTED): red painted into signTex at source in `public/round39.js`, right after the wall gradient: a translucent rect (globalAlpha 0.12, rgb(255, 34, 40)) over canvas u 216..949, v 20..206 (the projection of the old box on the quad). Rendered in the final tree: the rect sits under the opaque LIT fascia rects that are drawn later, so it never shows: the old box changed only 13 px vs R65 and read mean (186.9, 97.1, 129.0), MAD 33.27 vs R65 (186.8, 97.1, 129.0), MAD 33.26 - no visible change. Reverted; the sign board is already at reference colour (quad reading in the table above).

Step 2 result: R 186.9 (FAIL), G 97.1 (ok), B 129.0 (ok), MAD 33.27 (FAIL), peak 234 (ok); <= 200 px changed outside the box by a Step 2 lever: NOT met by 2a (pink light changed 4,485 px in x 100-460, y 190-320) and met by 2b (0 px, rect never rendered). The blocker is structural: 21.4% of the box is the unlit officer `r62-mid-figure` (R 92.6 vs ref 136.2) and the remaining dark non-quad pixels read (72.4, 35.7, 41.9) vs ref (112.0, 52.5, 98.5); the board itself reads (212.2, 72.9, 102.2) vs ref (212.8, 75.1, 98.9), MAD 25.93.

## Step 3 - ten identical census runs

Code change (`public/game.js`): in the R59 pin, every ped gets its own stream `p.__r65rng = detRng((0x5250 + i * 7919) >>> 0)`. The ped recycle loop (the branch that re-places a ped when it is farther than the range, the cause of 43 of 44 peds moving during the 20 fixed steps) and both `placePed` respawn calls now swap `Math.random` to that ped stream for the duration of the draws and restore it in `finally`. A recycled ped therefore lands in the same spot whatever else drew from the stream in that frame. `vh-lamp` children on the traffic cars: no code flips their visibility; they are pinned by the R59 traffic stream (traffic positions and kits are identical across runs), and the probe now counts them every run: 252 vh-lamp meshes in all ten runs.

Ten fresh app starts, `R63_CEN_SMALL=1`, 20 fixed steps of 0.05 s, high tier, live gameplay camera. Logs: `build/logs/r66cen1..10.out`.

| run | meshes | calls | tris | groups | vh-lamp | max frame calls (poll) | frozen frame calls | world fingerprint |
|---|---|---|---|---|---|---|---|---|
| 1 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 2 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 3 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 4 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 5 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 6 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 7 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 8 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 9 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 10 | 194 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |

States: {"walk": 44}. Instances 36, sprites 0. Frame calls <= 530 every run: yes (max poll sample 381, frozen census 265). Ten runs identical (world fingerprint: census groups, traffic, ped positions/states, car kits, near cars, queue state, NPC meshes): yes.

## Delivery

- APP_VERSION 3.46.0 (`public/game.js`), Update 67.
- Zip rebuilt at level 6: 223,189,031 bytes (212.8 MiB), sha256 `578a13dd9106500957e44f50d7c6ae85930f362ef85222b8d12ac9800ffd8f54`.
- Served zip: HTTP 200, bytes 223189031, served sha256 `578a13dd9106500957e44f50d7c6ae85930f362ef85222b8d12ac9800ffd8f54`, equal to local: True.
- Download page: HTTP 200, Update 67 text live: True.
- Relay `/__upload/init` reachable: 404.

## What is left

- Step 1: G misses the 114.0 ceiling by 0.3 (hero glass emissive 0x1a3cc4 x 0.98), and the band gate is broken at 51.69 (limit 48.73) by the same emissive. Next round: either find a blue source inside the box that does not sit in the band, or re-tune the glass and accept a smaller B gain. The flank panel needs a material that renders R around 88 (its linear red is far too low), which is a paint/light rig job.
- Step 2: the R deficit and MAD are the unlit officer `r62-mid-figure`. Next round: either give that actor a lit material with the same vertex colours (emissive/light response) or lift the lit-side vertex colours at source; no light and no sign paint can move it. A red signTex pass must be painted above the LIT fascia rects, not under them.
- Step 3 met: ten identical runs.
