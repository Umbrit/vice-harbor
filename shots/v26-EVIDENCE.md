# Update 23 (v3.2.0) - "A clean image and a full street on every tier": evidence

Build: from v3.1.0 (Update 22), `APP_VERSION = '3.2.0'`. Ship file: `ViceHarbor-Windows-x64.zip`, **219,498,277 bytes** (209.3 MiB), SHA-256 `9bfbbc31689772a92308e365096487a9b13fa696410f1d54ed8de44717ad1ec9` (built by `node tools/build-desktop.cjs`; HEAD length 219,498,277 and the SHA-256 of the downloaded live file match). Every picture comes from the Electron app on the software renderer (SwiftShader, no GPU) at 1280x720. Electron was driven by `tools/r3.cjs`.

## 1. Image quality: shakier edges killed

### What changed (`public/round21.js`, on by default)
- **TAA v2:** 24-sample Halton(2,3) sub-pixel jitter (+/-0.5 px). One 3x3 gather gives (a) a weighted prefilter (centre 4, cross 2, corner 1), (b) the min/max box and the mean/variance. Variance clip at mean +/- 2 sigma, intersected with the 3x3 box grown by 0.5.
- **History:** running average `1/(n+1)` up to 20 frames, then 0.05 (still) / 0.22 (moving) mixed by speed. Depth reprojection (motion vectors, speed below 64 px). Cut when the camera moves more than 2.5 m, the view direction dot drops below 0.992, or the scene changes.
- **Sharpen after resolve:** 0.18 with a soft limiter 0.22, in the copy quad; FXAA stays after it.

### Proof: 1:1 crops, same camera, same frozen frame (`shots/r22_evidence_aa.png`, table `r22_evidence_aa_table.png`)
Before = FXAA only (TAA off). After = Update 23 defaults. Edge noise = mean |luminance - 3x3 mean| on edge pixels (gradient above 0.06) x1000. Edge gradient = sharpness on the same pixels.

| crop (1:1, 480x270) | edge noise before | edge noise after | change | edge gradient before | edge gradient after | change |
|---|---|---|---|---|---|---|
| balcony railings and fire escape | 37.22 | **36.42** | -2.1 % | 158.5 | 154.0 | -2.8 % |
| palm head and wires | 38.55 | **25.97** | -32.6 % | 156.4 | 123.7 | -20.9 % |
| OCEAN VIEW neon tubes | 47.44 | **35.78** | -24.6 % | 194.6 | 172.9 | -11.1 % |
| hotel roofline and cornice | 39.61 | **29.15** | -26.4 % | 162.6 | 143.6 | -11.7 % |

All four crops are DOWN (Update 22: railings +15.1 %, neon +4.9 %). Costs: all four crops are softer (gradient -2.8 to -20.9 %); the railings margin is small (-2.1 %). Strong diagonals (palm fronds, railing bars, neon tube edges, roof cornice) are in these crops. Neon crop = camera (200.9, 1.9, 68.6) to (196.1, 4.1, 61.2), fov 30, 21.4 h (the Update 22 camera sat inside the double-parked van after the queue change).

### Proof: pan, whole frame, 4 frames (`shots/r22_evidence_pan.png`, rail camera, crop region 150,110,860,480 in the full frame)
| pan | dx per frame | raw edge flicker before | after | motion-compensated before | after |
|---|---|---|---|---|---|
| slow, 0.45 deg/frame | 10.1 px | 110.35 | **108.08** (-2.1 %) | 138.77 | **138.45** (-0.2 %) |
| fast, 2.4 deg/frame | 53.8 px | 158.04 | 162.52 (+2.8 %) | 169.18 | 173.62 (+2.6 %) |

Slow pan: small gain. Fast pan: slightly worse (+2.8 %). Raw = edge pixels of frame 0 against frame 1 (no compensation). Motion-compensated = the same edge pixels compared after shifting by the measured pan offset, so static noise is not counted as shimmer. Walking-speed translation was not measured (no translation rig this round): the slow pan (about 10 px per frame) is the nearest case.

### Graphics setting, cost, and why not MSAA
- `public/ui.js`: Graphics menu row **Image quality: Standard / Clean (1.5x supersample)**, saved with the other settings (`imageQuality`). `public/game.js`: Clean multiplies the render scale by 1.5 (2.25x pixels).
- Measured on high tier, same view, back to back (`r22_probe_d.out`): Standard 534 draw calls, 1,418,953 triangles, 0.75 fps; Clean 536 draw calls, 1,418,961 triangles, 0.50 fps (software GL). Same draw calls, 2.25x pixels.
- MSAA was not shipped: in this chain (jittered TAA history, HDR target, bloom, post) a 4x MSAA colour+depth target costs 4x the memory of the colour and depth buffers and a resolve per draw; it also does nothing for shading and specular aliasing. Clean supersamples everything at the same draw-call count. Not measured on a GPU.

## 2. Crowd and queued traffic on every tier (`public/round21crowd.js`, `round18.js`, `game.js`)

Same kinds, lower counts. Every new actor has a tier (0 low, 1 medium, 2 high/ultra); queued cars have a tier too (low 3 cars, medium 5, high/ultra 7). Counts below = actors and cars inside the camera frustum of the Ocean Drive street camera (209.4, 1.75, 38) to (202.5, 1.5, 78), fov 58. Day 13.0, sunset 17.55 and night 21.6 give the same counts (verified for low, medium, high, and ultra night).

| tier | actors in frustum | strip + new | moving / posed | kinds | cars | queued | parked + moving strip |
|---|---|---|---|---|---|---|---|
| low | 21 | 9 + 12 | 5 / 7 | 8 | 15 | 2 | 5 + 6 |
| medium | 51 | 26 + 25 | 10 / 15 | 11 | 25 | 3 | 12 + 6 |
| high | 64 | 28 + 36 | 16 / 20 | 11 (2 kids) | 26 | 4 | 12 + 6 |
| ultra | 64 | 28 + 36 | 16 / 20 | 11 (2 kids) | 28 | 4 | 14 + 6 |

Table: `shots/r22_evidence_tiers.png`; street pictures: `shots/r22_evidence_crowd.png`; log `r22_tiers.out` + ultra night from `r22_probe_c.out`. In world: 84 actors total (Update 22: 36 strip + 48 new).
Not exact: low shows 12 of the 17 new people and 2 of the 7 queued cars; medium 25 of 35 (the rest are outside the frustum or in other kinds).

## 3. Pose contact (`round21crowd.js`)

- Seat heights: promenade bench 0.6725 m, cafe chair 0.635 m, bus shelter bench 0.645 m. Sitters get the hips at the seat: measured hip height above the seat for 15 sitters: 0.080 to 0.092 m (log `r22_contact.out`, `__game.r21.contacts()`).
- New sea-wall railing prop `r21-seawall-rail` (x = 213.45, z 30 to 94, top rail top at 1.2325 m, posts every 2.56 m, balusters every 0.32 m; props 7 to 8). Leaners moved to x 212.82, spine 0.38, chest 0.18, arms UpperArm -0.95 / LowerArm -0.30 so the forearms rest on the top rail. Photographers x 213.12, bench sitters x 212.90, bus sitter x 195.25.
- 1:1 zoom crops (sitter, leaner, bus-stop sitter): `shots/r22_evidence_contact.png`.
- Not done: no IK, no cloth; contact is a static pose set to measured heights.

## 4. Queued cars: creep, engine off, restart (`round21crowd.js`)

- 3 groups (7 cars): grp0 sedan 89.9 + sports 95.6 + van 101.8 (x 205.05, heading -z); grp1 taxi 20.6 + sports 14.9 (x 200.35, +z); grp2 sedan 27.6 (x 205.05, -z). Period 16 s, hold 5.5 s, start offset 2.0 s per group.
- Follower model: front car 5.4 m/s; follower 4.2 m/s if gap > 2.35 m, stops if gap < 2.05 m (hard gap 1.95 m). Front car respawns at the tail (u = tail - 2.2) when u > 15 m. Stopped car: engine off after 3.0 s (`engT`), brake lamps dark; crank 0.65 s when the group goes, engine on, brake lamps dim rolling / bright stopped.
- Printout (`r22_queue.out`, `__game.r21.queueState()`): t=0.4 s all engines on (u=0); t=4.3 s grp0 engines off (all 3); t=9.7 s still off; t=11.0 s engine on, sedan z 88.64 (u 1.27, v 2.2); t=12.9 s sedan z 80.85 (u 9.05, v 5.4), sports u 3.83 v 4.2, van u -0.57 v 3.6.
- Strip: `shots/r22_evidence_queue.png` (rows t=0.4 hold on, t=4.3 engines off, t=11.0 restart + creep 1.27 m, t=12.9 front car 9.05 m and cars 2/3 rolling). Frame `r22_q_2_crank` was caught just before crank and is not used.
- Not done: no per-car engine audio; the sim runs in the fixed-actor layer and pauses with `queuePause`.

## 5. Reference match: MAD scan and piece-by-piece

| variant | ref_a | ref_b | d ref_a | d ref_b | decision |
|---|---|---|---|---|---|
| v3.1.0 (shipped Update 22) | 80.38 | 63.53 | | | baseline |
| v3.2.0 base (TAA v2 + sharpen, Update 22 post) | 80.37 | 63.88 | -0.01 | +0.35 | shipped |
| A: finish soft (toe 0, vig 0.16, shoulder 0.95, contrast 0.12) | 80.70 | 63.93 | +0.32 | +0.40 | worse: reverted |
| B: finish neutral | 80.76 | 63.94 | +0.38 | +0.41 | worse: reverted |
| T1: saturation 0.92 | 80.39 | 63.88 | +0.01 | +0.35 | no gain: reverted |
| T2: saturation 0.92 + warm 0.05 | 80.69 | 63.95 | +0.31 | +0.42 | worse: reverted |
| T4: shoulder 0.68 | 80.37 | 63.91 | -0.01 | +0.38 | no gain: reverted |
| T5: saturation 0.92 + warm 0.06 + shoulder 0.70 | 80.69 | 63.96 | +0.31 | +0.43 | worse: reverted |
| T6: TAA off (Update 22 post kept) | 80.53 | 63.29 | +0.15 | -0.24 | ref_b better, ref_a worse: not shipped |

Final refs saved with the shipped defaults: `shots/r22_ref_a.png`, `shots/r22_ref_b.png`; MAD recomputed: ref_a **80.38** (v3.1.0 80.38), ref_b **63.88** (v3.1.0 63.53, +0.35). Table: `shots/r22_evidence_mad.png`; pictures: `shots/r22_evidence_refs.png`.
- Piece check (v3.1.0 vs reference, regions): ref_a ours median luma 0.247 vs reference 0.491 (mids too dark), mean 0.344 vs 0.487, p95 0.848 vs 0.862, saturation 0.443 vs 0.298, sky [0.386, 0.387, 0.472] vs [0.432, 0.594, 0.655] (ours darker, less cyan). ref_b ours mean 0.198 vs 0.202 (equal), median 0.111 vs 0.150, p95 0.784 vs 0.568 (highlights hotter), p5 0.005 vs 0.028 (blacks crushed), saturation 0.747 vs 0.536, sky [0.150, 0.111, 0.277] vs [0.357, 0.192, 0.222].
- What was changed: nothing. Every post change aimed at those pieces (A, B, T1, T2, T4, T5) was equal or worse and is reverted. T6 shows the +0.35 on ref_b comes from TAA v2 + sharpen (+0.59 with TAA on vs off; ref_a benefits 0.15 from TAA). The Update 22 post stays; `state.temp` (white balance) exists in the finish pass but stays 0.

## 6. Draw-call budget, same probe as Updates 21 and 22 (`r22_probe_d.out`)

Start view after the three ref shots, 4 s rAF, `__game.renderInfo()`; single-frame check = `__game.r21.frameInfo()`.

| tier | budget | probe draw calls | inside | probe triangles | single-frame calls / triangles | fps (software) |
|---|---|---|---|---|---|---|
| low | 514 | **339** | yes | 542,518 | 339 / 542,518 | 1.25 |
| medium | 631 | **409** | yes | 1,045,110 | 407 / 1,000,868 | 1.0 |
| high | 590 | **540** | yes | 1,407,554 | 538 / 1,363,312 | 0.75 |
| ultra | 914 | **804** | yes | 2,505,086 | 535 / 1,338,476 | 0.5 |

v3.1.0 on the same probe: 327 / 400 / 535 / 545 calls. The budget holds at all four tiers (high 50 under, ultra 110 under). Note: ultra probe calls vary with live traffic at probe time (an earlier v3.2 run read 606, single-frame 535); the single-frame check is the stable number. Table: `shots/r22_evidence_budget.png`.

## 7. Not proven
- Railings still-noise gain is small (-2.1 %); all four crops are 3 to 21 % softer.
- Fast pan is slightly worse (+2.8 %); walking-speed translation was not measured.
- The new crowd is complete on high and ultra only; low 12 of 17 new people, medium 25 of 35.
- Engine stop/restart is state, brake lamps and motion only (no engine sound per car).
- Pose contact is kinematic (hips set to seat heights; lean arms posed to rail height); no IK, no cloth.
- MAD did not improve (ref_b +0.35, ref_a 0.00).
- Windows GPU frame rate and Windows behaviour were not tested here (software GL only).
- Logs: `r22_final_a.out`, `r22_final_b3.out`, `r22_final_c.out`, `r22_final_d.out` (AA), `r22_pan_rail.out`, `r22_pan_fast.out`, `r22_tiers.out`, `r22_contact.out`, `r22_queue.out`, `r22_refsave.out`, `r22_probe_d.out`, `r22_probe_c.out` (ultra night), `r22_mad*.out`; builder `build/research/mk_r22_evidence.py`.

---

# Update 22 (v3.1.0) - "The picture and the crowd": evidence

Built from v3.0.0 (Update 21). Ship file: `ViceHarbor-Windows-x64.zip`, **219,494,592 bytes** (209.3 MiB), SHA-256 `69f19e81c40ca45eb32abdd4eecbbe958a6592eed0980a6ea90c5aaf298c4eec` (built by `node tools/build-desktop.cjs`, checked against the live file after upload). Every picture here comes from the Electron app on the software renderer (SwiftShader, no GPU) at 1280x720, 100 percent resolution scale. Electron was driven by `tools/r3.cjs` with the scripts listed at the end.

## 1. Image quality

### What changed
- `public/round21.js`: a temporal anti-aliasing pass (TAA) right after the scene render. The camera projection gets 16 Halton(2,3) sub-pixel jitter steps; the history is reprojected with depth (un-jittered view-projection matrices); the history is clamped to the 3x3 neighbourhood of the current frame (0.22 of the range); a cut resets the history (no history, camera moved more than 2.5 m, view direction dot below 0.992, scene change); the history ping-pongs in half-float targets; the result is blended at alpha 0.20 and FXAA runs after it. 2 extra draws when on (TAA + copy), 1 when off.
- Far haze (`hazeTick`): clear-weather fog density is held at 0.00261 (Update 21 about 0.0015) and never reduced in rain or dusk. It is not removed at distance.
- R18 strip movers now wrap at 70 m outside the strip (was 16 m).

### Proof: 1:1 crops, same camera, same frozen frame
Before = FXAA only (Update 21 path, TAA off). After = TAA + FXAA. Picture: `shots/r21_evidence_aa.png` (1:1, 480x270 crops from the same frames).

| crop (1:1, 480x270) | edge noise before | edge noise after | change | edge gradient before | edge gradient after |
|---|---|---|---|---|---|
| balcony railings and fire escape | 37.13 | 42.75 | **+15.1 %** | 158.1 | 170.2 |
| palm head and wires | 38.71 | 36.86 | -4.8 % | 156.6 | 147.9 |
| OCEAN VIEW neon tubes | 47.27 | 49.60 | **+4.9 %** | 202.3 | 206.9 |
| hotel roofline and cornice | 39.56 | 39.42 | -0.4 % | 162.3 | 161.9 |

Edge noise = mean |luminance - 3x3 mean| on edge pixels (gradient above 0.06) x1000. Edge gradient = mean gradient on the same pixels (sharpness check: it must not fall by much).

### Proof: slow pan
5 frames, camera yaw advances 0.45 degrees per frame (about 14 px per frame; a slow walk/turn). Script `sc_r21_aa_pan.cjs`, pictures `shots/r21_evidence_pan.png`.

| pan (palm head and wires) | raw edge flicker | motion-compensated edge flicker |
|---|---|---|
| FXAA only | 69.41 | 53.45 |
| TAA + FXAA | 66.91 (-3.6 %) | 48.27 (**-9.7 %**) |

Flicker = mean |frame_t - frame_{t-1}| on edge pixels x1000; motion-compensated = frames aligned by phase correlation (shift 4 px in x each step), then the high-pass difference on mutual edge pixels.

### What is NOT proved here
- The still-frame noise number fell on 2 of 4 crops only. On the railings and the neon tubes it rose (sharper edges with residual sub-pixel aliasing), and single-pixel overshoot counts rose too. TAA keeps edges sharper; it did not make the still crops numerically cleaner everywhere.
- The slow-pan gain is small (-9.7 %). Stair-steps are still visible at 1:1 on high-contrast diagonals.
- Resolution scaling: the screenshots are taken at 100 percent (`photoRes(1)` restores the base pixel ratio). Scaling below/above 100 percent was not re-measured in this round.

### Draw distance fade at 300 m
Fog is FogExp2: haze = 1 - exp(-(density * d)^2) with density 0.00261:

| distance | 100 m | 150 m | 200 m | 300 m | 400 m |
|---|---|---|---|---|---|
| v3.1.0 haze | 6.6 % | 14.2 % | 23.8 % | **45.8 %** | 66.4 % |
| v3.0.0 haze (0.0015) | 2.2 % | 5.0 % | 8.7 % | 18.3 % | 30.2 % |

Picture: `shots/r21_far300_day.png` (camera at the south end of Ocean Drive looking north; the strip ends at 152 m and reads through the haze; the far city beyond it sits in 30-45 percent haze). Limitation: the strip is 152 m long, so the 300 m number is the fog curve applied to the far city, not 300 m of strip geometry.

## 2. Crowd and traffic

### What was added (`public/round21crowd.js`, joins the R18 strip actors on high and ultra)
48 new people (21 moving, 27 posed) on top of the 36 R18 strip actors = 84 in the world:

| behaviour / pose | count | notes |
|---|---|---|
| walking groups | 3 groups (7 people) | walk together, talk heads turn |
| couples | 3 (6 people) | walk arm in arm, close |
| zebra crossers | 4 | two crossings (z 24 and z 86) |
| joggers | 2 | walk-run along the promenade |
| bench sitters (sit, sitback, sitphone) | 10 | 5 benches on the promenade |
| cafe sitters (sit, sitcross, sitphone) | 4 | tables at the Ocean View cafe |
| leaners (lean, leanwall) | 5 | sea wall and shopfront wall |
| road workers (shovel, hail) | 3 | cones and a roadworks board |
| vendor | 1 | new cart with umbrella |
| bus stop queue (wait) | 3 | new shelter (frame, glass, sign) |
| photographers (photog) | 2 | at the railing, facing the beach |
| queued / double-parked cars | 7 | at the lights and the kerb; brake lights on |
| extra moving cars | 3 | join the 9 R18 movers |

11 poses in total: sit, sitback, sitcross, sitphone, lean, leanwall, photog, shovel, hail, vendor, wait. 7 merged props (bus stop frame, glass, sign; cart; cart umbrella; cones; roadworks board). The pose layer re-applies bones every tick while frozen and R20's gait layer skips these actors (`noGait`).

### Numbers: actors and cars inside the camera frustum (high tier, frozen frame, `__game.r21.crowdCount()`)
Camera: Ocean Drive road at 13.0 h, 17.55 h, 21.6 h; and the 300 m road view (15.0 h). Pictures: `shots/r21_evidence_crowd.png`, `shots/r21_crowd_day.png`, `r21_crowd_sunset.png`, `r21_crowd_night.png`, `r21_far300_day.png`.

| view | actors | of which R18 / new | moving / posed | kids | cars | queued | parked R18 | moving R18 |
|---|---|---|---|---|---|---|---|---|
| Ocean Drive day (13.0 h) | **69** | 33 / 36 | 17 / 19 | 2 | **30** | 7 | 14 | 6 |
| Ocean Drive sunset (17.55 h) | **69** | 33 / 36 | 17 / 19 | 2 | **30** | 7 | 14 | 6 |
| Ocean Drive night (21.6 h) | **67** | 33 / 34 | 15 / 19 | 2 | **30** | 7 | 14 | 6 |
| road view toward 300 m (15.0 h) | 56 | 31 / 25 | 10 / 15 | 0 | 23 | 4 | 11 | 6 |
| ref_a preset (16.9 h, close framing) | 19 | 12 / 7 | 3 / 4 | 0 | 13 | 3 | 7 | 3 |

Kinds in the day view: sunbather 6, walker 5, stander 22, gwalk 12, cross 4, jog 1, sitter 10, leaner 5, worker 3, photog 1. Draw calls inside the camera frustum are counted even if a body is partly hidden behind a car.

### What is NOT proved here
- Low and medium tiers do not show the 48 new actors (R18 `maxA` 12 and 34, all original actors). The new crowd and the 7 queued cars are high/ultra only.
- The new cars are queued/stationary at the lights; they do not drive off when the light changes (the base traffic lights are not simulated for them).
- Seated, leaning and hand poses are static bone poses; no IK contact on seats, tables or railings. Walk groups and couples move in a straight line; they do not steer around obstacles.

## 3. Post and colour

### What changed
- Own bloom: bright pass (threshold 0.86, knee 0.16) -> 2 blur passes at half resolution -> additive composite (strength 0.42, radius 1.0). 4 draws replace the 11-draw UnrealBloom pass; it only acts on light sources above the knee.
- Finish pass (last): filmic S-curve (contrast 0.22), black point toe 0.012, saturation 1.05, colour-keeping highlight shoulder at 0.80 (luminance compresses, chroma is kept), vignette 0.34.
- A "before" state reproduces the Update 21 path (old bloom, no shoulder, no finish, no TAA, base fog) on the same frozen frame and camera.

### Pictures: `shots/r21_evidence_post.png`
Rows: the sun over the city at 17.35 h (elevated camera over the beach), the shaded hotel shopfront corner at 13.0 h, the Ocean View neon at 21.4 h. Before left, after right.

| shot | bright pixels (> 0.82 lum) | colour of bright pixels (mean saturation) | white-clipped pixels (all channels > 0.94) | darkest 5 % luminance | pixels below 0.02 | p99 luminance |
|---|---|---|---|---|---|---|
| sun, before | 310,640 | 0.0714 | 0 | 0.1087 | 1 | 0.877 |
| sun, after | 308,319 | **0.0794 (+11.2 %)** | 0 | **0.0893** | 4 | 0.878 |
| shaded corner, before | 49,032 | 0.1415 | 0 | 0.0419 | 0 | 0.859 |
| shaded corner, after | 48,580 | 0.1412 | 0 | **0.0369 (-11.9 %)** | 0 | 0.859 |
| neon, before | 40,822 | 0.0973 | 0 | 0.0056 | 96,482 | 0.864 |
| neon, after | 35,627 | **0.1073 (+10.3 %)** | 0 | **0.0020** | 159,499 | 0.861 |

Reading: highlights keep more colour (sun +11 %, neon +10 %), the top of the range does not clip (p99 unchanged, 0 white-clipped pixels), the dark end is not washed out (darkest 5 % falls 12-18 %, and 65 % more neon-night pixels reach true black). The shaded corner shot is the recessed hotel frontage with open doorways at midday; a true room interior was not re-shot this round (interiors need the gameplay path).

### Five reference presets re-shot (high tier, frozen, same cameras as Update 21)
Pictures: `shots/r21_evidence_refs.png`; single frames in `shots/r21/r21_ref_a.png`, `r21_ref_b.png`, `r21_beach_day.png`, `r21_beach_sunset.png`, `r21_beach_night.png`.

| preset | camera / hour | MAD vs GTA VI reference v3.0.0 | MAD v3.1.0 | change | draw calls (reset + 1 render) | triangles | actors / cars in frame |
|---|---|---|---|---|---|---|---|
| ref_a | Ocean Drive, 16.9 h | 80.26 | 80.38 | +0.12 | 857 | 1,886,600 | 19 / 13 |
| ref_b | Ocean View front, 21.4 h | 62.81 | 63.53 | +0.72 | 902 | 2,131,615 | 37 / 19 |
| beach_day | beachfront strip, 12.5 h | - (no GTA ref) | - | - | 780 | 1,946,351 | 63 / 24 |
| beach_sunset | beachfront strip, 17.35 h | - | - | - | 786 | 1,941,219 | 63 / 24 |
| beach_night | beachfront strip, 21.5 h | - | - | - | 782 | 1,901,008 | 63 / 23 |

Honest result: MAD got slightly worse on both reference pairs (+0.12 and +0.72, 0-255 scale). The frames changed content (queued cars, parked cars, new people) and gained haze and TAA; the post chain was not tuned against the MAD number. The other three presets have no GTA VI reference frame, so no MAD is reported for them.

## 4. Budget

Same probe as Update 21 (`sc_r21_probe2.cjs` = `sc_r20_probe2.cjs`): three reference shots, `refEnd()`, start view, `setQuality(tier)`, 1.8 s, 4 s of rAF frames, read `__game.renderInfo()`. Log: `build/logs/r21_probe2e.out`. Table image: `shots/r21_evidence_budget.png`.

| tier | budget | v3.0.0 probe | **v3.1.0 probe calls** | inside | triangles | single frame calls (probe3) | single frame triangles | fps |
|---|---|---|---|---|---|---|---|---|
| low | 514 | 327 | **327** | yes | 503,604 | 334 | 534,556 | 1.25 |
| medium | 631 | 599 | **400** | yes | 1,004,094 | 401 | 793,008 | 1.0 |
| high | 590 | 619 (29 over) | **535** | yes, 55 under | 1,348,463 | 541 | 1,184,082 | 0.75 |
| ultra | 914 | 676 | **545** | yes | 1,403,654 | 542 | 1,215,345 | 0.75 |

**The budget holds at all four tiers.** High is 535 against 590 (was 619): 84 under v3.0.0. Single-frame check (`sc_r21_probe3.cjs`, `r21_probe3b.out`; v3.0.0: 324 / 644 / 636 / 659).

Where the calls went (high tier, `__game.r21.breakdown()` at ref_a, reset + one render per step, log `r21_budget1.out`):
- one 4-draw light bloom replaces the 11-draw UnrealBloom pass (-7); TAA adds 2 when on;
- every strip actor in view uses the single-draw close body: 84 actors (R18 + new) at 1 colour draw + 1 shadow draw inside 14 m, instead of 8-10 skinned meshes each; actors behind the camera draw nothing; close bodies are pre-built once when the crowd is created, one per tick after that (max 8);
- R18 parked cars follow the strip range; R18 movers and queued cars are culled at 95 m (before, "isTraffic=false, isParked=false" cars were drawn at any distance, which is what pushed ultra to 950 in the first probe run);
- city people use the single-draw close body out to 17 / 26 / 30 m (medium / high / ultra) instead of the 8-10 draw rig band, impostor beyond;
- close-body shadows only inside 14 m.

Full reference views on high are heavier than the probe (GTAO is on at high and ultra): ref_a 857 calls / 1.89 M triangles, ref_b 902 / 2.13 M, beach_day 780 / 1.95 M; crowd day view 807 / 2.25 M with 69 actors and 30 cars in frame. GTAO alone was 142 calls at ref_a. This is stated plainly: the probe budget holds, the full strip view draws more than the probe.

## Reproduce
- R21 module: `public/round21.js` (TAA, bloom, finish, haze, view/compare/series/count/breakdown debug). Crowd: `public/round21crowd.js`. Wiring: `public/game.js` (R21 ctx, tick, APP_VERSION 3.1.0); `public/round19.js` (actor LOD, city ped LOD, shadow range); `public/round18.js` (maxA 12 / 34 / 999, mover wrap, extra movers, staged parked cars); `public/round20.js` (noGait skip).
- Scripts: `sc_r21_aa_a.cjs`, `sc_r21_aa_b.cjs`, `sc_r21_aa_neon.cjs`, `sc_r21_aa_pan.cjs`, `sc_r21_final1.cjs` (5 presets), `sc_r21_final2.cjs` (crowd views + 300 m road), `sc_r21_final3.cjs` (post pairs), `sc_r21_probe2.cjs`, `sc_r21_probe3.cjs`, `sc_r21_budget.cjs`, `sc_r21_diag4.cjs`, `sc_r21_diag5.cjs`, `sc_r21_diag6.cjs`; metrics `r21_metrics.py`; evidence composer `mk_r21_evidence.py`.
- Logs: `build/logs/r21_*.out`; build summary `build/logs/r21_build.out`.
- Pictures: `shots/r21_evidence_aa.png`, `r21_evidence_pan.png`, `r21_evidence_post.png`, `r21_evidence_crowd.png`, `r21_evidence_refs.png`, `r21_evidence_budget.png`, `r21_evidence_aa_table.png`, and the individual frames in `shots/r21/`.
