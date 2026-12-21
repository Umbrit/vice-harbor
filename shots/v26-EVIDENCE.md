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
