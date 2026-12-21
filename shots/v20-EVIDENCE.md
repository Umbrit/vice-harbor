# Update 16 (v2.5.0) — evidence and before/after proofs

**Build:** `ViceHarbor-Windows-x64.zip` — 219,365,482 bytes (209.2 MiB), SHA-256 `5a4a0915a0180f8d64d173e8704bb18efe897823532673bf193aa1145b4e2485`
**Download page:** https://vice-harbor-75dm0r.freebuff.site/download/ (the zip is not attached to the release; the release links the page)
**Tests:** Linux build VM, Electron 45.8.2, **no GPU** (SwiftShader software OpenGL, 1–2 fps). Every number below was printed by this build in that VM unless it says otherwise.
**Not proven here:** Windows behaviour, a real graphics card, a physical controller, and anything that needs ears (see §6).

Pictures are in `shots/`. "Before" numbers marked *v2.4.0* are computed from the v2.4.0 web build (`build/research/v24_web/`) and the shipped Walk/Run clips; the before pictures `r16_before_*.png` were taken with the v2.4.0 build (files from the v2.4.0 zip) at the same place as the after pictures.

---

## 1. Locomotion — "how it feels to move"

### 1.1 Foot planting (foot-slide per step, cm)

**What changed:** legs are solved in code (`round15.js`): clips play at the speed-matched rate, each planted foot is locked to the ground point where it lands (two-bone IK), and strafe, back-pedal and crouch-walk use a procedural gait instead of the forward Walk clip.

**Before (v2.4.0 code + clips, `build/research/r16_before.py`):** the clips move a planted foot backward at 1.37 m/s (Walk, 0.754 m over a 0.55 s stance) and 4.52 m/s (Run, 0.59 m over 0.13 s). v2.4.0 scaled Walk to `clamp(speed/1.5, 0.7, 1.6)` (crouch `speed/0.9`, cap 2.2) and Run to `clamp(speed/4.7, 0.75, 1.65)`, then slid the foot the difference for the stance time.

| Move (speed) | v2.4.0 clip + rate | foot speed | stance | **v2.4.0 slide / step** |
|---|---|---|---|---|
| Walk (Alt), 1.6 m/s | Walk ×1.067 | 1.46 m/s | 0.516 s | **7.1 cm** |
| Jog, 4.2 m/s | Walk ×1.600 (cap) | 2.19 m/s | 0.344 s | **69.0 cm** |
| Sprint, 7.6 m/s | Run ×1.617 | 7.31 m/s | 0.080 s | **2.3 cm** |
| Crouch walk, 2.1 m/s | Walk ×2.200 (cap) | 3.02 m/s | 0.250 s | **−22.9 cm** (feet skid backward) |
| Strafe L/R while aiming, 2.6 m/s | forward Walk ×1.600 on a sideways root | 2.19 m/s back, 2.6 m/s sideways | 0.344 s | **117 cm** |
| Back-pedal while aiming, 2.6 m/s | forward Walk ×1.600 on a backward root | 4.79 m/s | 0.344 s | **165 cm** |

**After (measured in the v2.5.0 build, `build/logs/r16_ev_loco.out`, `r16_ev_nums.out`):** the same measurement counts how far the planted foot travels over the ground; "clip only" is with the IK lock off, "locked" is the shipped behaviour.

| Move | clip, rate | steps | clip only | **locked slide / step** | foot height error |
|---|---|---|---|---|---|
| Walk 1.6 m/s | Walk ×1.48 | 7 | 25.7 cm | **0.4 cm** | 1.67 cm |
| Jog 4.2 m/s | Run ×0.93 | 11 | 7.6 cm | **0.3 cm** | 1.11 cm |
| Sprint 7.6 m/s | Run ×1.69 | 16 | 6.9 cm | **0.0 cm** | 0.77 cm |
| Start and stop | Walk / Run | 3 | 21.0 cm | **0.5 cm** | 1.81 cm |
| Strafe L, strafe R, back-pedal 2.6 m/s | procedural gait | — | — | **0.0 cm** (feet locked) | foot y 0.094 m |
| Crouch walk 2.1 m/s | procedural gait | — | — | **0.0 cm** | foot y 0.070 m |

Note: the in-engine "clip only" column is the speed-matched clip without the lock, so it shows the clip's own unevenness (7–26 cm), not the v2.4.0 rate mismatch (69 cm). Both definitions are stated so the two columns are not mixed.

### 1.2 Turning: lean and pivot

- Lean into a jog turn: 0.106 → 0.165 → 0.186 rad (6.1° → 10.7°), yaw rate −3.86 rad/s at turn start (`r16_ev_loco.out`: turn0..turn3). Feet stay locked through the turn: slide 0.3 cm/step.
- 180° pivot on the spot: jog 2 steps, clip-only 26.8 cm/step → **0.0 cm** locked, body drift 0.2 cm, feet turn 17°; walk 2 steps, 24.5 → **0.4 cm**, drift 1.0 cm, yaw 32° (`r16_ev_nums.out`: pivot).

### 1.3 States (each one checked in the build: clip/gait, speed, foot height)

`r16_ev_gait_{idle,walk,jog,sprint,crouch,crouchwalk,strafeL,strafeR,backpedal}.png`, numbers in `r16_ev_loco.out` (`sheet_*`): idle → Idle ×1; walk → Walk ×1.48 at 1.6 m/s; jog → Run ×0.93 at 4.2 m/s, one foot in the air (y 0.605 m) one planted (0.096); sprint → Run ×1.69 at 7.6 m/s (foot y 0.629 / 0.096); crouch idle → Idle; crouch walk → procedural gait, w=1, 2.1 m/s, feet 0.07 m; strafe L/R and back-pedal → procedural gait, w=1, 2.6 m/s.

### 1.4 Kerbs, steps, slopes

- Kerb (6.2 cm high, ground 0 → 0.0618 m over x 5.04–5.15): 9 steps, step-ups 1, step-downs 1, clip-only 20.3 → **0.5 cm/step** locked, foot height error 1.86 cm, step dip 0.78 cm.
- Hill Road slope from (−196.0, −160.0) height 6.26 m to (−205.5, −157.4) height 11.97 m: rise 5.71 m over 9.8 m (58 % grade, 30°): 4 steps, 1.2 → **0.1 cm/step** locked, foot height error **4.37 cm** on this steep slope (0.8–1.7 cm on flat ground). This is stated as measured: the IK target is the slope plane, the worst error is on the steepest part.

### 1.5 Vault and mantle (fixed duration, real animation, lands on the far side)

Simulated in 1/60 s steps from the start pose; `z` is metres forward from the wall (`r16_ev_parkour.out`, `r16_ev_vault.out`):

| Spot | kind | duration | height peak | forward pitch / roll | end |
|---|---|---|---|---|---|
| Low wall (`r16_strip_lowwall.png`) | vault | **0.55 s** (sim 0.55) | 1.099 m at k 0.485 | 0.42 / −0.50 rad | z 26.05 → 27.95, idle |
| Fence (`r16_strip_fence.png`) | vault | **0.55 s** (sim 0.55) | 1.149 m at k 0.485 | 0.42 / −0.50 rad | z 26.05 → 27.95, idle |
| Bin (`r16_strip_bin.png`) | mantle | **0.80 s** (sim 0.80) | 1.026 m at k 0.5 | 0.49 / 0.10 rad | z 26.05 → 27.95, idle |
| Window (`r16_strip_window.png`) | mantle | **0.90 s** (sim 0.90) | 1.026 m at k 0.5 | 0.49 / 0.10 rad | z 26.05 → 27.95, idle |

Before (v2.4.0): no vault or mantle existed — the player walked around walls; there is no before picture to take. The prompt reads `T · VAULT (0.55 s)` and the landing shows "Vaulted.".

### 1.6 Cover (wall and car)

`r16_strip_coverwall.png`, `r16_strip_covercar.png` (`r16_ev_parkour.out`):
- Wall: enter, slide along cover **1.15 m**, blind fire 1 shot, pop out to aim, leave with T (reason "key"); cover time 2.62 s. Prompt: `A / D SLIDE ALONG COVER · LMB BLIND FIRE · RMB POP OUT TO AIM · T LEAVE`.
- Car: enter, slide **1.44 m**, blind fire 1 shot, leave with T; 1.97 s.

### 1.7 Ragdoll into get-up (pose matches where the body landed)

`r16_strip_rag.png` (7 frames, side camera), `r16_ev_rag.out`, `r16_ev_parkour.out`:
- Knock → fall → lands prone at pitch **1.50 rad (86°)**; the get-up starts from that exact landed pose (`landedPitch 1.50`, variant prone), lasts **1.35 s**, ends in idle, the body does not slide (0 cm).
- Smoothness: largest bone rotation between two 1/60 s get-up steps is **11.9°** (LowerLeg_L, k 0.52). Raw log note: the last strip sample prints `maxStepDeg 124.87` — that sample compares the get-up pose with the first Idle-clip frame (hand-off), not two get-up frames.

---

## 2. Shooting and melee

### 2.1 Recoil: controllable climb and recovery (`r16_ev_combat2.out`, `r16_ev_fight.out`)

5 aimed shots at the same aim point, 0.24 s apart, camera pitch printed after each shot (`recoilInfo()`):

| Shot | camera pitch | R15 climb added | R15 drift (alternating) | R15 climb still carried |
|---|---|---|---|---|
| 1 | −1.16° | 0.51° | +0.09° | 0.51° |
| 2 | −1.96° | 0.61° | −0.12° | 0.66° |
| 3 | −2.73° | 0.71° | +0.16° | 0.77° |
| 4 | −3.50° | 0.82° | −0.19° | 0.88° |
| 5 | −4.26° | 0.92° | +0.23° | 1.00° |

- Recovery of the R15 part (fight run, sampled every 1/60 s after the last shot): 0.111° → 0.046° → 0.019° → 0.008° → 0.003° → **0° at 0.35 s**; ≤ 0.01° from 0.22 s.
- After the burst the camera rests at −3.27° (peak −4.26°): R15's climb recovers fully; the rest is the base game's own recoil climb, which the player pulls down (the game had no recovery movement before Update 16).
- Camera shake: peak 0.22, settles in **100 ms** (`shakeInfo`).

### 2.2 Hit flinch (`build/logs/r16_flinch.out`, `r16_ev_flinch2.out`, `r16_strip_flinch.png`)

- Real aimed shot (aimK 0.996) at a pedestrian 4.7 m ahead: `flinch total 1, part torso, dmg 10, amp 0.93`.
- Flinch lasts 0.34 s: Spine −0.30 rad, Chest −0.22 rad, Head −0.48 rad (adds to the walk animation, scaled by hit strength), arms/legs guard for arm/leg hits.
- Strip frames are a fixed-clock preview of the same pose (`flinchSet`, t = 0.03 / 0.10 / 0.18 / 0.28 s) because 1.4 fps cannot sample a 0.34 s flinch.

### 2.3 Impact decals persist

- `r16_ev_decals_1.png`: photo of the yard wall right after the burst; 6 shots → **3 holes**; **6 s later: still 3** (`r16_ev_final.out`). Hole position (20.46, 1.19, 26.84).
- Second test (`r16_ev_combat2.out`): 12 shots → **11 holes**, still 11 after 6 s. Hole life is 600 s.

### 2.4 Melee: punch, block, shove timing (10-frame strips, k = 0.05 … 0.95)

`r16_strip_melee_jab.png`, `r16_strip_melee_shove.png`, `r16_strip_melee_block.png` (`meleeInfo()` in `r16_ev_combat2.out`):

| Move | duration | hit moment | phases shown in the strip |
|---|---|---|---|
| Jab / cross | 0.24 s | k 0.38 = **0.091 s** | wind-up k < 0.30, strike 0.30–0.52, recover |
| Hook | 0.40 s | k 0.38 = 0.152 s | same split (not in the strip) |
| Shove | 0.30 s | k 0.30 = **0.090 s** | arms drive forward k 0.15–0.45, recover |
| Block | raises in **0.07 s**, drops in 0.09 s | — | frames 1–6 guard held, frame 7 lower, frames 8–10 back down |

### 2.5 Officers: dive, call-out, flinch at three ranges

`r16_strip_cops.png` (ranges photo + dive at 6 / 15 / 30 m), `r16_ev_cops2.out`:
- Wide shot `r16_ev_cops_ranges.png`: three officers held at **6, 15 and 30 m** from the player, each with the call-out bubble "Gun! Get down!" (cop 0 at x 206, cop 1 at 215, cop 3 at 230; player at 200).
- Each officer was hit-flinched (hit clock 0.12 s of 0.5 s, body rolled back) and then dived for cover: dive 0.55 s, frame at 0.26 s; e.g. 6 m officer: (206.0, 120.0) → (206.9, 119.0), body pitched 1.32 rad forward, 1.3 m sideways.
- Bug found and fixed while capturing this: the officer speech-bubble layer was created hidden (`display:none`), so call-out bubbles never showed. Now visible.

---

## 3. Vehicles

### 3.1 Per-class handling (`r16_ev_veh2.out`; one test per class, measured by `driveSim`)

| | Sedan | Sports | Pickup truck |
|---|---|---|---|
| Top speed (10 s / 6.5 s / 16 s run) | 108 km/h | **165.6 km/h** | 51.3 km/h (16 s) |
| 0–60 mph | 3.88 s | **1.48 s** | not reached in 16 s |
| Suspension travel peak (accel) | 4.13 cm | 4.41 cm | 3.19 cm |
| Body pitch peak (accel) | 2.92° | 3.79° | 0.59° |
| Brake from ~97 km/h: distance | **105.5 m** | **146.3 m** | (brake test from 51.1 km/h: not stopped in the window) |
| Brake dive / suspension | 5.21° / 8.41 cm | 4.64° / 5.49 cm | 0.96° / 4.40 cm |
| Slalom: speed | 88.4 km/h | 126.4 km/h | 44.4 km/h |
| Slalom: max lateral g | 1.92 | 2.59 | 0.62 |
| Slalom: body roll | 7.09° | 6.14° | 1.83° |
| Slalom: suspension | 8.28 cm | 4.41 cm | 3.28 cm |
| Tyre-mark drops in the slalom | 202 | 572 | 750 |
| Sound gear shifts up / down | 4 / 0 | 5 / 0 | 5 / 1 |

- The pickup is slow by design numbers: 0–60 mph is not reached within the 16 s window; top in 16 s is 51.3 km/h. Stated as measured.
- Lateral g is computed from the actual yaw rate × speed (`latAcc = |speed × yawRate|`). The handling is arcade (tyres are not a grip-limited model), so values above 1 g are normal in this game.
- Photo `r16_ev_veh_sedan_corner.png`: end of the sedan slalom on Harbor Bridge — 202 tyre marks behind the car, tyre smoke, suspension settling. (The sports and pickup corner photos came out with a torn-off wheel and damage messages from the base damage model; they are not used here.)

### 3.2 Gear changes, dump valve, tyre chirp (`r16_ev_veh2.out`)

- Gear model (`sound.js` hold time 0.55 s): every shift prints direction, gear, speed and engine Hz: sedan 2→3 at 37.9 km/h, 3→4 at 55.0, 4→5 at 68.7 (93 Hz); sports 3→4 at 93.7 km/h … 5→6 at 138.9; truck 5→4 at 44.8 km/h (82 Hz), 4→5 at 43.1 (56 Hz) — with hysteresis so it does not hunt.
- Dump valve (fast cars, on lift-off / upshift at high rpm): sports brake run: **15 dump events**, e.g. gear 4 at 94.2 km/h (rpm 0.88) and gear 5 at 94.4 km/h (rpm 0.18). Sedan and truck: 0.
- Tyre chirp + marks on grip break: Hills Road 106 s run: **58 chirps**, 9 dump events, 16 upshifts, 14 downshifts. Marks dropped: 52 in a 40 s lap.

### 3.3 Two-minute drive test: Harbor Bridge + Hills Road (sports car, 14 s + 106 s = 120 s)

| | Harbor Bridge (14 s) | Hills Road (106 s) |
|---|---|---|
| Top speed | **165.6 km/h** | 77.4 km/h |
| 0–60 mph | **1.48 s** | — |
| Max lateral g | 3.47 | **3.45** |
| Body roll peak | 6.47° | 6.34° |
| Body pitch peak | 4.68° | 4.52° |
| Suspension peak | 5.52 cm | 5.26 cm |
| Distance | 227.9 m (178 → 342, to the end of the bridge) | 1651.2 m, 4 laps |
| Shifts up / down, dumps, chirps | 8 / 8, 0, 0 | 16 / 14, 9, 58 |

Braking distance from the separate brake test: **146.3 m from 96.9 km/h** (sports), 105.5 m from 96.7 km/h (sedan).

---

## 4. Camera

### 4.1 Over-the-shoulder aim + shoulder swap (`r16_ev_cam.out`, `r16_strip_aim.png`)

- Before (v2.4.0, `r16_before_aim.png`): aiming keeps the plain centred third-person camera 6 m behind the player; the camera position does not change at all (x 194.00, y 2.10, z 120.85 in both hip and aim — `getCam()`).
- After: RMB aim eases the camera from the hip camera (194.22, 2.07, 120.74) to the over-the-shoulder camera (196.95, 1.77, 119.38) — 2.75 m closer, 1.36 m to the right shoulder, lower.
- Timing: **50 % at 0.067 s, 95 % at 0.283 s, 99 % at 0.417 s**; frames at aimK 0.25 / 0.50 / 0.75 / 1.00 in the strip.
- Shoulder swap (N): camera z 120.62 (right) → 120.19 at 30 % → 119.38 (left), 1.24 m travel, swapK ends 0.998; frames in the strip.

### 4.2 Subtle aim assist (`r16_ev_assist.out`)

- Pedestrian 18 m ahead, 0.36 m left of the crosshair (1.15° off): the camera turns **0.745°** toward him over 0.5 s; he ends 0.49° off the crosshair. Cone 1.35°, maximum pull 1.35°, eased (k = 1 − e^(−7·dt)).
- Pedestrian 2.86° off the crosshair (outside the cone): **no pull** (lastDeg 0).

### 4.3 Quick-settling shake

Peak 0.22, settles in **100 ms** (`shakeInfo` in `r16_ev_combat2.out`); the assist and camera stop pulling while blind-firing from cover.

---

## 5. First launch: default graphics tier and frame target

**What changed:** on the first start the game picks a tier from the GPU (not from a timer or a "slow VM" guess), shows the pick in a banner, and targets 60 fps. The choice is saved; it can be changed in Esc → Graphics; Auto mode adapts.

- First-run banner in this VM (`r16_smoke_boot.png`): **"GRAPHICS: LOW · picked for SwiftShader (software renderer) — software renderer (no real GPU) — aims at 60 fps. Auto mode adapts. Change it in Esc → Graphics."**
- Before (v2.4.0, `r16_before.out`): `state()` has no tier fields at all; localStorage quality `low`, gfx `null`; no first-run tier notice existed.
- Tier pick (`classifyGPU`, run in Node on the shipped function):

| GPU string | Tier | Reason |
|---|---|---|
| SwiftShader Device (Subzero) (Google) | low | software renderer (no real GPU) |
| Intel UHD Graphics 620 | low | weak integrated / legacy GPU class |
| Intel Iris Xe Graphics | medium | hardware GPU, mainstream class |
| AMD Radeon(TM) Graphics (integrated) | medium | hardware GPU, mainstream class |
| Apple M1 | medium | hardware GPU, mainstream class |
| NVIDIA GeForce GTX 1650 | medium | hardware GPU, mainstream class |
| NVIDIA GeForce RTX 3060 | **high** | discrete GPU (RTX / RX 6000+ / Arc / Apple M-series Pro class) |
| AMD Radeon RX 6600 | **high** | discrete GPU (RTX / RX 6000+ / Arc / Apple M-series Pro class) |

- **High tier on this VM is not usable:** `r16_high.out` — 23 frames in 22.9 s = **1.01 fps** at High (285 draw calls, 582,949 triangles) on SwiftShader. Low on the same VM: 1.3–1.6 fps (HUD, `r16_smoke_boot.png`). The 60 fps target is for real GPUs and **is not proven here**.

---

## 6. What is not proven

1. **60 fps on any real graphics card.** This VM has no GPU. Low = 1.3–1.6 fps, High = 1.01 fps here. The tier pick and the 60 fps target are logic + a table of GPU names, not a measured frame rate on hardware.
2. **Windows.** Everything ran in Linux Electron with the same web payload. The zip was built and its contents checked, not launched on Windows.
3. **A physical controller.** Pad code exists in the game; no controller was connected.
4. **Sound by ear.** Gear shifts, dump valve and tyre chirp are proven by the sound model's printed events (gear, Hz, dump times), not by listening.
5. **Foot-slide before/after on the same definition for every move.** The v2.4.0 numbers are computed from the shipped clips and the v2.4.0 code; only the v2.5.0 numbers are measured in the running build.
6. **Steep-slope foot error.** 4.37 cm on the 58 % Hill Road slope (0.8–1.7 cm on flat ground).
7. **Flinch strip timing.** The four flinch frames are a fixed-clock preview of the same pose (`flinchSet`); the real hit is proven by the printed event (total 1, torso, dmg 10, amp 0.93).
8. **Truck acceleration.** 0–60 mph was not reached in the 16 s test window (51.3 km/h top).

---

## 7. Files

- Strips: `r16_strip_lowwall.png`, `r16_strip_fence.png`, `r16_strip_bin.png`, `r16_strip_window.png`, `r16_strip_rag.png`, `r16_strip_coverwall.png`, `r16_strip_covercar.png`, `r16_strip_melee_jab.png`, `r16_strip_melee_shove.png`, `r16_strip_melee_block.png`, `r16_strip_cops.png`, `r16_strip_flinch.png`, `r16_strip_aim.png`.
- Photos: `r16_smoke_boot.png`, `r16_high_tier.png`, `r16_before_hip.png`, `r16_before_aim.png`, `r16_ev_aim_hip.png`, `r16_ev_aim_1..6.png`, `r16_ev_gait_*.png`, `r16_ev_jog_0..5.png`, `r16_ev_sprint_0..5.png`, `r16_ev_walk_0..5.png`, `r16_ev_turn_0..5.png`, `r16_ev_cover_*`, `r16_ev_decals_1.png`, `r16_ev_cops_ranges.png`, `r16_ev_cops_{6,15,30}_0/1.png`, `r16_ev_veh_sedan_corner.png`, `r16_ev_veh_{sports,truck}_corner.png` (damaged-car shots, not used as proof), `r16_ev_lowwall/fence/bin/window/rag_*.png` (source frames of the strips).
- Logs: `build/logs/r16_*.out`; scripts: `build/research/sc_r16_*.cjs`, `r16_before.py`, `r16_before.json`, `r16_fk.py`.
