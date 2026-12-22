# Round 30 / Update 31 (v3.10.0) - a face that reads at arm's length

All runs: VM with SwiftShader software rendering (high tier unless stated, 1280 x 720 captures, 640 x 360 MAD metric). No number here is a Windows frame rate.

## 1. Goal 1 - one continuous head at source, three builds, three hair lengths

- New head generator in `public/life.js` (spliced from `build/research/r30_face_v3.js`): one lofted skull-to-jaw surface (`face30Surface`), ears, nose wings, cheekbones and lips displaced in the same grid (no separate parts); the R19 cranium, jaw, hair clumps and hat block is skipped while the R30 head is on (`public/round19.js`); the far `face-kit` mesh is hidden (`public/round28.js`) because the hi mesh now carries brows, lashes, lips, ears, glasses and hat.
- Eyes: eyelids wrap over the eyeball sphere (`Rl = Re + 1.0 mm`), an eye opening is cut in the grid, the lid crease / upper fold / lower lid / orbit recess are grid displacements; sclera, iris, limbal ring, pupil and catchlight sit inside the socket. Lashes are strip geometry on the upper lid margin; brows are a stroke-textured band.
- Hair: a scalp-following shell from the hairline (with gaps that show the scalp) plus layered strand cards; three lengths from the R18 palette: short (no bun / no long hair), mid (bun), long (long hair, falling behind the shoulders).
- Shape cards: `shots/r30/r30-shape.png` (lit, wireframe, flat-lit clay front / three-quarter / side). Head comparison cards at 0.9 m and 2.0 m beside reference head crops: `shots/r30/r30-heads-09.png`, `shots/r30/r30-heads-20.png`. Hair lengths: `shots/r30/r30-hair.png`. Frames: `shots/r30/frames/r30_head_*.png`, `r30_shape_*.png`.

| build | model | hair | face mesh tris (grid / total) | hair cards |
|---|---|---|---|---|
| 1 | casual-man | short | about 15990 per head (mean over 8 heads on screen) | scalp shell + layered strand cards |
| 2 | business-woman | mid (bun) | about 15978 per head (mean over 7 heads on screen) | scalp shell + layered strand cards |
| 3 | casual-woman | long | about 15955 per head (mean over 3 heads on screen) | scalp shell + layered strand cards |

## 2. Goal 2 - skin tone tuned per build

Metric: luma = mean Rec.709 luma (0..255), sat = mean per-pixel (max-min)/max on a 110 x 145 px face crop at 0.9 m (`(585,320)-(695,465)` of the 1280x720 frame). Reference crops: ref_24 (405,110,485,190) sunlit face for builds 1 and 3; ref_06 (1008,192,1084,268) shaded face with glasses for build 2 (her pick faces away from the sun: sun offset -1.67 rad).

| build | reference crop | ref luma | ref sat | default luma (ratio) | default sat (ratio) | tuned luma (ratio) | tuned sat (ratio) | in 0.95..1.10 |
|---|---|---|---|---|---|---|---|---|
| casual-man | ref_24.jpg [405, 110, 485, 190] | 152.8 | 0.317 | 122.4 (x0.801) | 0.639 (x2.016) | 148.9 (x0.974) | 0.335 (x1.057) | YES |
| business-woman | ref_06.jpg [1008, 192, 1084, 268] | 57.2 | 0.446 | 33.8 (x0.590) | 0.551 (x1.235) | 58.5 (x1.021) | 0.436 (x0.978) | YES |
| casual-woman | ref_24.jpg [405, 110, 485, 190] | 152.8 | 0.317 | 153.3 (x1.004) | 0.381 (x1.202) | 153.8 (x1.006) | 0.346 (x1.091) | YES |

Tone values (baked in `FACE_TONE_MODELS` in `public/life.js`):

| build | albedo gain | saturation | subsurface colour (uSss) | wrap |
|---|---|---|---|---|
| casual-man | 1.38 | 0.21 | 0.85 / 0.52 / 0.46 | 0.85 |
| business-woman | 2.20 | 0.48 | 0.85 / 0.58 / 0.50 | 0.90 |
| casual-woman | 1.01 / 0.99 / 0.97 | 0.71 | 0.90 / 0.55 / 0.45 | 0.85 |

Card: `shots/r30/r30-tone.png`. Frames: `r30_tone_b{1,2,3}_{d,t}.png` (default and tuned).

## 3. Goal 3 - ref_a cold vs warm: cause, before and after

Cause: the environment-map refresh in `public/realism.js` (`state.update`) had a 0.03 dead band (`Math.abs(envFactor - state._lastEnvFactor) > 0.03`) and read `m.userData.baseEnv` lazily. `carPaint()` in `public/round20.js` raised `baseEnv` to 1.25 for clearcoat paint but did not set `envMapIntensity`, so the first traverse after spawn applied 0.88 (stale value) and the clearcoat paint stayed at 0.88 / envMapIntensity 1 on a cold ref_a. After any other view made the traverse run again (envFactor 0.85 vs 0.9832, diff 0.133 > 0.03) the same paint jumped to 1.06 and then 1.23. Fix: `if (envKey !== state.envKey || envFactor !== state._lastEnvFactor)` (no dead band) and `carPaint()` now also sets `m.envMapIntensity = userData.baseEnv * envFactor`.

| run | ref_a cold (first view) | ref_a cold repeat | ref_a warm (after ref_c, ref_b, ref_d) | warm - cold | frame mean abs diff cold vs warm | car paint envMapIntensity cold / warm |
|---|---|---|---|---|---|---|
| before fix | 72.8921 | 72.8921 | 73.2773 | **0.3852** | 1.1555 | 0.88 / 1.23 |
| after fix | 73.2746 | 73.2746 | 73.2746 | **0.0000** | 0.0000 | 1.23 / 1.23 |

- Before: cold ref_a 72.8921, warm ref_a 73.2773 -> difference 0.3852 (> 0.05). Paint groups: cold `1/1.25/0.88/1` (ref_a) vs warm `1/1.25/1.23/1`; after: cold and warm both `1/1.25/1.23/1` and every scored frame is bit-identical (frame mean abs diff 0.0000).
- Cross-process: the after-fix cold ref_a in a fresh process reads 73.2746; cold repeat frames are bit-identical. Logs: `build/logs/r30_cold_before.out`, `build/logs/r30_cold_after.out`; scenario `build/research/sc_r30_cold.cjs`.
- Note: this scenario freezes the view with `photoCam` and `r29.det`; the four-pair MAD harness below uses `r21.view` and reads its own numbers.

### Four-pair MAD table (deterministic harness, no warm view, high tier)

Same harness for all three R30 rows: deterministic mode (`r29.det`), high tier, no warm view, `R26_SHIP=1` with R26 defaults, `R24BASE`, `r28.set` ship = people / hotelWash / cloth / steps 1, washK 0.6, faceR 5 m.

| variant | ref_a | ref_b | ref_c | ref_d | delta vs R30 ship |
|---|---|---|---|---|---|
| R29 ship (recorded in Round 29, R29 harness config) | 73.104 | 52.361 | 62.423 | 68.879 | not comparable (config) |
| R30 ship (head layer on) | 73.236 | 53.186 | 62.441 | 71.334 | +0.000 / +0.000 / +0.000 / +0.000 |
| R30 face layer off (`faces0`) | 73.452 | 53.262 | 62.463 | 71.334 | +0.217 / +0.077 / +0.021 / +0.000 |
| R30 Goal 3 env fix reverted (`faces0`, same harness) | 72.942 | 53.231 | 62.418 | 71.367 | -0.294 / +0.046 / -0.024 / +0.033 |

- R30 ship - faces0: **-0.217 / -0.077 / -0.021 / +0.000**; R30 ship - env fix reverted: **+0.294 / -0.046 / +0.024 / -0.033**. No pair is worse by more than +0.5, so nothing was reverted.
- The R30 head layer moves ref_a by -0.22 and leaves ref_b / ref_c / ref_d within 0.08. The Goal 3 env fix costs +0.29 on ref_a and is neutral on ref_b / ref_c / ref_d (it is kept: Goal 3).
- Against the R29 recorded row, ref_a and ref_c match within 0.13 and 0.02. ref_b (+0.82) and ref_d (+2.45) read the same with the face layer off (53.262 / 71.334) and with the Goal 3 env fix reverted (53.232 / 71.367), so those two gaps are not moved by R30 code: the R29 run passed r26 / r24 overrides in its VARS that were not recorded; this run uses the R26 defaults and `R24BASE`. Logs: `build/logs/r30_mad.out`, `build/logs/r30_ab.out`; frames `r30mad_{ship,faces0}_*.png`, `r30ab_faces0_*.png`.

## 4. Goal 4 - budget

| tier | calls | budget | status | tris | face heads on / face tris |
|---|---|---|---|---|---|
| low | 314 | 514 | inside | 621465.3333333333 | 7 / 110334 |
| medium | 427 | 631 | inside | 1012507.3333333331 | 7 / 110334 |
| high | 586 | 590 | inside | 1520636.6666666667 | 8 / 125696 |
| ultra | 593 | 914 | inside | 1657936.666666667 | 10 / 156342 |

Call attribution at high tier (`r21.frameInfo` after 3 frames; `r28.set` levers):

| state | calls | tris | face heads on / face tris |
|---|---|---|---|
| all | 590 | 1695182.0000000002 | 11 / 172234 |
| people0 | 554 | 1219855 | 0 / 0 |
| people0_steps0 | 556 | 1258224 | 0 / 0 |
| people1_steps0 | 586 | 1793798.0000000007 | 12 / 187508 |
| people1_steps1 | 582 | 1782422.666666667 | 11 / 170914 |

- Face layer cost per close actor: one merged mesh, **one draw call**, about **15,700 triangles** per head (budget probe: 15,634-15,762 across tiers; 0.9 m captures: 15,950-15,980; mean of the high-tier probe = 15,712), one shared material per model name, hidden beyond `faceR` = 5 m. Measured net effect at high tier: +7 draw calls for 8 heads within range (R29 579 -> R30 586), because the R30 head replaces the R19 cranium, jaw and hair-clump meshes.
- Log: `build/logs/r30_budget.out`; scenario `build/research/sc_r29_budget.cjs` (same probe as Round 29).

## 5. Not proved

- No Windows frame rate was measured. All numbers are VM SwiftShader software rendering.
- The head is stylised: one continuous surface with displaced features, not a scanned or sculpted mesh; at 0.9 m the eyes, brows and lashes read in the VM frames, but the likeness to the reference faces is approximate.
- Build 2 and build 3 wear sunglasses (R18 palette); their eyes are covered in the 0.9 m frames, so the eye and brow proof rests on build 1.
- GLB-skinned peds and the R12 hero share the same R30 generator; the hero mouth rig (teeth, jaw) was not re-photographed this round.
