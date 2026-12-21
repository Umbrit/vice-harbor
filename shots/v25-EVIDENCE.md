# Update 21 (v3.0.0) — "Motion and light": evidence

Every number below was printed by the packaged build (`build/out/ViceHarbor-Windows-x64.zip`, payload run in Xvfb with software GL) or measured on the PNG files that build saved. Logs: `build/logs/r20_*.out`. Raw shots: `shots/r20/`.

## 0. Build, live file, method

- Zip `ViceHarbor-Windows-x64.zip`: **219,477,617 bytes (209.3 MiB)**, SHA-256 `6731e47269e96668ca78d3bed57273d29c7378318c4c874c8962f617632361ea` (Electron 45.8.2, Windows x64). The zip holds `ViceHarbor-Windows-x64/resources/app/web/round20.js` (byte-identical to `public/round20.js`) and the updated `game.js`, `round18.js`, `round15.js`.
- Live page https://vice-harbor-75dm0r.freebuff.site/download/ shows `Update 21 · v3.0.0`, `219,477,617 bytes (209.3 MiB)`, the same SHA-256 and the Update 21 highlights. The live zip was downloaded again and hashed: same size and same SHA-256 (see section 7).
- Code: new `public/round20.js` (`createRound20`: gait layer, bounce pass, shadow ramp, materials); `public/game.js` wires it (`R20ref.tick(dt)` after `R19ref.tick(dt)`, `__game.r20`, `APP_VERSION '3.0.0'`); `public/round15.js` debug exposes `groundAt`; `public/round18.js` adds the missing `walk: !!walk` flag so the promenade walkers translate along the strip.
- Method: `node tools/r3.cjs build/research/sc_r20_*.cjs high 1`, one Electron at a time, quality tier **high** unless stated. Software GL: boot about 20 s, one saved frame 12–27 s.
- Pixel difference: mean absolute RGB difference (0–255) over the 1280x720 frame, same method as v2.9.0 (`ref_a` against `/tmp/gta6ref/ref_24.jpg`, `ref_b` against `/tmp/gta6ref/ref_06.jpg`). Re-measured on the saved v2.9.0 PNGs: 83.72 and 63.06 (reported last round as 83.70 and 63.05; 0.02 is rounding).

## 1. Character motion

The gait layer runs after the clip animation wrote the bones. It adds world-axis rotations on top of the clip pose for hips, spine, chest, neck, head, arms and hands, and replaces the legs with a planted-foot gait (two-bone IK, same solve as the player in `round15.js`). It runs on the R18 strip actors and on city pedestrians that show the close body (5,616–5,936 triangles), inside the normal game loop; `R20.tick` skips it while the reference camera freezes the world (`pedsFrozen`), so the five light presets keep the same pose as v2.9.0.

**Ten-frame strips, one full gait cycle each** (`sc_r20_strips.cjs`, `r20_strip_*.out`; body `casual-man`, photo camera follows the body, fov 34–36):

![Walk strip](r20_strip_walk.jpg)

![Run strip](r20_strip_run.jpg)

| strip | frames | period | speed | hip Y over the cycle | hip sway | planted foot travel (front to back) | swing foot lift |
|---|---|---|---|---|---|---|---|
| walk front/side | 10 | 0.76 s | 1.35 m/s | 0.887–0.917 m (3.0 cm) | ±1 cm | +0.33 m to −0.32 m, flat at 0.09 m | to 0.17 m |
| run front/side | 10 | 0.46 s | 4.30 m/s | 0.800–0.846 m (4.6 cm) | ±1.5 cm | +0.52 m to −0.51 m, flat at 0.09 m | to 0.28 m |

Frame numbers from `r20_strip_walk_side.out` / `r20_strip_run_side.out` (foot Z relative to the body, m):

- walk: f0 L +0.17, f1 +0.07, f2 −0.04, f3 −0.14, f4 −0.24 (all on the ground, y 0.09) — then f5 −0.32 y 0.12, f6 −0.15 y 0.17, f7 +0.14 y 0.17, f8 +0.33 y 0.12, f9 +0.27 y 0.09.
- run: f0 L +0.45 → f4 −0.37 on the ground, f5 −0.51 y 0.15, f6 −0.37 y 0.24, f7 −0.05 y 0.28, f8 +0.30 y 0.26, f9 +0.52 y 0.18. Right foot is half a cycle behind (left at 0.62–1.0 swing while right is planted).

**Printed gait numbers** (`sc_r20_motion.cjs`, `r20_motion5.out`; demo body `casual-man`, 120 Hz substeps, achieved foot position read back from the Foot bone after IK in every stance frame):

| case | steps | planted-foot drift (cm/frame) | foot height error (cm) | hip vertical travel | hip side travel | shoulder counter-twist | arm swing | torso lean |
|---|---|---|---|---|---|---|---|---|
| idle 6 s | 0 | 0.00 | 0.00 | 0.0 cm | 4.09 cm | 1.7° | 0.0° | 1.0° |
| walk 1.35 m/s (10 s) | 26 | 0.00 (max 0.00) | 0.00 | 7.66 cm (0.884–0.960 m) | 2.09 cm | 7.7° | 25.0° | 2.0° |
| run 4.3 m/s (8 s) | 34 | 0.08 (max 15.2, first frames) | 0.09 | 5.00 cm (0.799–0.849 m) | 3.20 cm | 18.3° | 39.0° | 8.4° |
| curved walk (0.9 rad/s turn) | 8 | 0.14 (max 3.97) | 0.24 | 3.22 cm | 1.30 cm | 7.4° | 24.7° | 2.0° |

- **Idle weight shift:** 4.09 cm side-to-side hip travel, breathing on the spine, head scan −13.8° to −8.3° over the sampled window.
- **Walk/run blend on speed:** gait weight `w` goes 0 → 1 with speed above 0.22 m/s (rate 7/s); the body clip follows the speed (Idle / Walk / Run). Stance share of the cycle: 0.62 at walk, 0.45 at run.
- **Turn-in-place:** facing jumps by 126°; the body yaw follows at 7.5 rad/s: 21.5° at 0.05 s, 64.5° at 0.15 s, 107.4° at 0.25 s, 126.1° at 0.65 s; `ctl.root` yaw offset −104.6° → −61.6° → −18.6° → 0°; head lead reaches +29.3° (turn test) and up to +40.9° in the first turn-in-place run.
- **Torso lean into acceleration:** acceleration term `clamp(acc * 0.022, −0.09, +0.16) rad` on the spine; 8.4° at run, 2.0° at walk.
- **Head look:** when the camera is within 9 m the head turns toward it (up to ±0.95 rad, reduced by half at full speed) with a 0.35 neck / 0.65 head split; the head counter-rotates against the shoulder twist so the gaze stays steady.
- **Relaxed wrists:** hands rotate 0.20 rad toward fingertips-down (sign calibrated per character at the first frame), plus a small follow-through with the arm swing.
- **Live loop check** (`sc_r20_live.cjs`, `r20_live.out`): R18 walker `runner-woman` at z 47.77 → 47.08 → 46.50 with `w` 0.7 → 1.0, `phase` 0.11 → 0.33, 2 planted steps; `casual-man` z 62.25 → 62.38. Shot: `shots/r20_live.jpg`.

![Live walkers](r20_live.jpg)

**What changed in round18.js:** the 8 promenade actors had `kind: 'walker'` but no `walk` flag, and `R18.tick` moves walkers only `if (a.walk && a.kind === 'walker')`. They therefore walked on the spot since Update 19. One flag (`walk: !!walk`) makes them translate along the promenade; the reference presets reset them to `z0` and freeze them, so the five preset shots are unchanged.

## 2. Contact with the world

**R20 demo body** (same read-back as above; `r20_motion5.out`):

| case | result |
|---|---|
| kerb: road (y 0) at x 198.8 walking −x over the west kerb (top 0.15 m) | 1 step-up, planted-foot drift 0.00 cm/frame, foot height error 0.00 cm, final body y 0.15, lean 5.2° |
| test stair: 4 steps, rise 0.16 m, going 0.30 m, top landing (mesh `r20-demo-stairs`, built for this check) | 4 step-ups, mean drift 0.33 cm/frame (max 11.5 during swing), foot height error 1.39 cm, spine bend 14.4° |

The stair is a plain 4-step box mesh placed in the road for the test (`__game.r20.demoStairs`); there is no walkable building stair in the city yet.

**Player planting numbers (Update 16 IK), re-measured on this build** (`sc_r20_reg.cjs`, `r20_reg.out`; `__game.r15.sim`, 1.2 s warm-up then 2–3 s):

| case | lock slide (cm/step) | raw slide (cm/step) | foot height error (cm) | v2.5.0 reported |
|---|---|---|---|---|
| walk | 0.4 | 22.7 | 1.72 | 0.4 |
| jog | 0.3 | 11.0 | 1.22 | 0.3 |
| sprint | 0.8 | 21.0 | 1.09 | 0.0 |
| strafe | 0.3 | 12.2 | 1.19 | 0.0 |
| back-pedal | 0.3 | 9.5 | 1.18 | 0.0 |
| start / stop | 1.6 | 45.6 | 4.62 | 0.5 |
| kerb (road → pavement, walk) | **0.5** | 25.5 | 1.62 | 0.5 |
| kerb (jog) | 0.2 | 8.1 | 1.18 | — |
| hill slope 57% (at −184, −232), walk | **0.4** | 22.0 | 1.90 | 0.1 |
| hill slope 57%, jog | 0.0 | 4.3 | 1.30 | 0.1 |

`round15.js` locomotion code was not changed this round (only a `groundAt` accessor was added to its debug object). Walk, jog, kerb and slope match the old numbers; sprint, strafe, back-pedal and start/stop read slightly higher than v2.5.0 because this script is not the old bench (different spot, durations and step counts on a 0.75 fps software renderer); treat those four as measured now, not as a like-for-like comparison.

**Hands resting on surfaces when leaning: not done.** No animation or IK puts a hand on a wall, rail or table. The hand bones only get the wrist relaxation.

## 3. Light

**Bounce + sky fill:** one new `ShaderPass` (`r20-bounce`) sits right after the colour grade: a 12-tap ring blur at about 1.5 % of the screen adds (a) colour from bright neighbours into darker pixels (mask by neighbour luminance 0.30–0.80 and this pixel below 0.80) and (b) a cool sky fill into pixels below 0.30 luminance (`uFill` 0.075 by day, ×0.30 at night; `uBounce` 0.70 by day, ×0.70 at night). A soft shoulder keeps added light from clipping.

**Shadow ramp:** each frame the shadow box base is read back from the environment update (tier half extent 30/42/52/60 m) and widened by `1 + 0.85 × lowK` while the sun is low (`lowK = 1 − smooth(0.12, 0.72, sunY)`): 52 m → 88.6 m at 16.9 h (ref_a), 52 m → 96.2 m at 17.8 h (dusk shot). Near the horizon (`lowK2 = 1 − smooth(0.06, 0.24, sunY)`) the sky term drops by up to 16 % and the sun rises by up to 13 %, so shadow zones get darker. A larger shadow box spreads the depth map over more metres: the edge penumbra widens and the map re-renders on its normal schedule (no extra shadow pass).

**Same five presets, before (v2.9.0) and after (v3.0.0)** (`sc_r20_light.cjs` mode `refs`, `r20_light_refs.out`):

![Five presets before and after](r20_light_before_after.jpg)

| preset | MAD vs GTA VI reference v2.9.0 | MAD v3.0.0 | change vs v2.9.0 PNG (light + materials) |
|---|---|---|---|
| ref_a (16.9 h) | 83.70 | **80.26** | 7.72 |
| ref_b (21.4 h) | 63.05 | **62.81** | 5.73 |
| beach_day (12.5 h) | — (no reference frame) | — | 10.17 |
| beach_sunset (17.35 h) | — | — | 11.78 |
| beach_night (21.5 h) | — | — | 4.08 |

**Piece by piece, same build** (`r20_light_ab2.out`; frames in `shots/r20/refs_ab/`):

![Light pieces toggled](r20_light_ab.jpg)

| config | ref_a MAD | ref_b MAD |
|---|---|---|
| both off (bounce off, ramp off) | 83.07 | 63.54 |
| ramp only | 83.06 | 63.46 |
| bounce only | 80.40 | 62.89 |
| **bounce + ramp (shipped)** | **80.25** | **62.79** |

Every piece helps or is neutral: the bounce pass moves ref_a by −2.7 and ref_b by −0.65; the shadow ramp adds −0.10 to −0.15 on top. **What was reverted:** the first ramp version also applied the sun/sky strength change at golden-hour sun height (`sunY` 0.28). Measured: ref_a 80.25 with strength ramp at 0.16 vs 80.72 without (and 80.66/80.72 in a second run) — the number got worse by about 0.4, so the strength ramp was limited to `sunY < 0.24` and ref_a returned to 80.25–80.40 (run-to-run noise about ±0.15 from moving traffic). Night bounce and fill were also cut (night bounce ×0.15 instead of ×0.55, night fill ×0.30 instead of ×0.45) because the first setting raised ref_b to 63.13–63.35 (worse than 63.05); after the cut ref_b reads 62.79–62.84.

**Low sun, shadow softness and darkness** (`sc_r20_light.cjs` mode `dusk`, `r20_light_dusk.out`, ref_a camera at 17.8 h; frames `shots/r20/dusk/`):

![Dusk shadow ramp](r20_dusk.jpg)

![Dusk crop](r20_dusk_crop.jpg)

- shadow box 52 m (ramp off) vs 96.2 m (ramp on); with all pieces on the frame differs from the all-off frame by mean |diff| 8.62 (26.2 % of pixels beyond 8/255); the ramp alone changes it by 4.74 (7.6 % of pixels), and the crop shows the darker, softer shadow on the road beside the white car.

## 4. Materials

- **Car paint:** every car body material (`MeshPhysicalMaterial`) gets clearcoat 1.0 (was 0.65–0.85 at build, set to 1.0 in game.js for the base livery), clearcoat roughness 0.032, and its environment factor raised to at least 1.25 so the sky reflects in the lacquer. No extra mesh or pass.
- **Window glass:** the two hotel glass meshes (`r18-hotel-glass`, `r18-condo-glass`) move from a standard material (roughness 0.10, metalness 0.45, env 1.35) to a physical material (roughness 0.045, metalness 0.55, env 1.75, clearcoat 1.0, clearcoat roughness 0.03) with a 256×256 wavy normal map (three horizontal waves, one slow vertical wave, normal scale 0.32). Reflections bend across the pane. **No refraction of the interior:** the window texture behind the glass is the same one as before, so the interior does not shift.
- **Asphalt (`r18-road`):** shader injection in world space: two fbm fields pick low spots (`puddle` mask), near-field grain (70 cells/m, faded out from 3 m to 16 m so it does not shimmer), standing water sets roughness to 0.035, darkens the colour 0.42× and tints it slightly cool. Puddle amount: 0.55 by day, 0.95 in the night asphalt shot.
- **Chrome:** already present from Update 20 (door handles, trim, bumpers share the same physical body material), and it now reflects more because the environment factor is higher. No separate chrome change.

| A/B case | mean abs diff, off vs on | pixels changed > 8/255 |
|---|---|---|
| car (white supercar, day) | 9.42 | 40.2 % |
| car2 (dark supercar, day) | 6.23 | 22.7 % |
| asphalt day (grain) | 9.48 | 38.5 % |
| asphalt night (low puddles 0.55) | 2.98 | 6.7 % |
| asphalt night (puddle 0.95, neon) | 6.15 | 18.8 % |
| hotel glass, front (day) | 5.03 | 16.4 % |
| hotel windows, long lens (day) | 7.82 | 28.6 % |
| hotel windows, long lens (dusk) | 6.76 | 20.0 % |

![Materials A/B](r20_mats.jpg)

![Material crops](r20_mats_crops.jpg)

## 5. Budget (draw calls, same probe)

`sc_r20_probe2.cjs` = the v2.9.0 probe (`sc_r19_probe2.cjs`): three reference shots, then start view, `setQuality(tier)`, 4 s of `requestAnimationFrame` frames, read `__game.renderInfo()`. `sc_r20_probe3.cjs` adds a single-frame count (`renderInfo.reset()` then one render, `__game.r20.frameInfo()`). `sc_r20_budget.cjs` toggles all Round 20 pieces off and on in the same run.

| tier | v2.9.0 probe calls | v3.0.0 probe calls (`r20_probe2.out`) | v3.0.0 single frame (`r20_probe3.out`) | R20 off → on single frame (`r20_budget.out`) | v2.9.0 / v3.0.0 fps |
|---|---|---|---|---|---|
| low (budget ~514) | 514 | **327** | 324 | 309 → 320 | 1.5 / 1.25 |
| medium (budget ~631) | 631 | **599** | 644 | 613 → 619 | 1.0 / 1.0 |
| high (budget ~590) | 590 | **619** | 636 | 615 → 622 | 0.75 / 0.75 |
| ultra (budget ~914) | 914 | **676** | 659 | 676 → 654 | 0.75 / 0.75 |

Triangles, probe2: low 570,431, medium 1,199,625, high 1,466,483, ultra 1,528,783 (v2.9.0: 952,151 / 1,112,863 / 1,369,866 / 2,386,762).

What this says, plainly:

- Low, medium and ultra are inside the old numbers. **High is 29 above the old probe value (619 vs 590)**, and the single-frame read is 636. In the same run with every Round 20 piece switched off, high reads 615, so about 25 calls of the difference are the scene itself (how many cars and people are visible when the probe runs; the same probe read 327–516 calls at low in two runs of the same build). The fixed cost of this round is **one draw call per frame** (the bounce pass) plus small changes in what is visible.
- Frames per second: high and ultra unchanged at 0.75, medium 1.0 unchanged, low 1.25 vs 1.5 before (one software-GL frame is over a second long, so this is ±1 frame in 4 s).
- The shadow ramp adds no shadow render: it changes the shadow camera before the scheduled shadow update.

## 6. What is NOT proven, and what Amrit must run on a Windows PC

Not proven on this build:

- **Glass refraction:** window glass bends reflections with a normal map; it does not refract the interior (a parallax or transmission pass would re-render the scene behind the glass).
- **Hands on surfaces while leaning:** not added. Leaning characters do not put a hand on a wall, rail or table.
- **Stairs:** only the 4-step test mesh in the road was walked. No stair in the city was tested because none is walkable.
- **Per-person look targets:** the head-look target toward the camera was measured in the turn test; the look at another person or object was not set up.
- **Walkers at the ends of the promenade:** the turn at `zMin`/`zMax` flips the facing by 180°; the turn-in-place was verified in the demo body (126° jump), not filmed on a live walker at the strip end.
- **Slope for the R18 actors:** the spine bend on a slope was verified on the test stair and on the R15 hill slope; R18 strip actors only walk on flat ground.
- **Real GPU frame rate, a physical controller, sound by ear, and Windows behaviour:** the zip is built and hashed on Linux and never run on Windows.

For Amrit on a Windows PC:

1. Unzip `ViceHarbor-Windows-x64.zip`, run `ViceHarbor.exe`, click to play. Check `v3.0.0` on the title/menu version line.
2. Walk to Ocean Drive and watch the promenade walkers for a minute: they should stride with planted feet, swing arms, and turn in place at the ends of the strip.
3. Look at the road at night near the neon: low spots should read as standing water; look at a car in daylight: paint should show sky reflection.
4. Run the five reference presets if you want to compare with your own captures (`__game.r18.refShot('ref_a')` etc. from the debug console, `ViceHarbor.exe --debug`).

## 7. Live file check

- Page `https://vice-harbor-75dm0r.freebuff.site/download/` (fetched after the final deploy): `Update 21 · v3.0.0`, `219,477,617 bytes (209.3 MiB)`, SHA-256 `6731e47269e96668ca78d3bed57273d29c7378318c4c874c8962f617632361ea`, `Update 21 highlights` present.
- Live zip downloaded again from `https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip`: **219,477,617 bytes**, SHA-256 `6731e47269e96668ca78d3bed57273d29c7378318c4c874c8962f617632361ea` — identical to `build/out/ViceHarbor-Windows-x64.zip`. HEAD: HTTP 200, content-length 219477617, etag `9e1a246de1a641475baeac0a68cddd6d-30`.
- Upload relay `/__upload/init`: HTTP 404 after the production worker was restored (`worker.js` 1,559 bytes, no upload route).
- GitHub: `README.md` and `shots/v25-EVIDENCE.md` committed on `main`; release `v3.0.0` has no zip attached (the download page is the only zip host).

## 8. Files of this round

- `public/round20.js` (new, 41,860 bytes), `public/game.js`, `public/round15.js` (debug accessor only), `public/round18.js` (`walk: !!walk` flag), `public/download/index.html`, `README.md`, `shots/v25-EVIDENCE.md`.
- Scripts: `build/research/sc_r20_motion.cjs`, `sc_r20_strips.cjs`, `sc_r20_light.cjs`, `sc_r20_mats.cjs`, `sc_r20_reg.cjs`, `sc_r20_live.cjs`, `sc_r20_probe2.cjs`, `sc_r20_probe3.cjs`, `sc_r20_budget.cjs`, `mk_r20_evidence.py`.
- Images: `shots/r20_strip_walk.jpg`, `r20_strip_run.jpg`, `r20_light_before_after.jpg`, `r20_light_ab.jpg`, `r20_dusk.jpg`, `r20_dusk_crop.jpg`, `r20_mats.jpg`, `r20_mats_crops.jpg`, `r20_compare_a.jpg`, `r20_compare_b.jpg`, `r20_live.jpg`; raw PNGs under `shots/r20/` (strips 40, refs 5, refs_ab 8, dusk 4, mats 16, live 2).
