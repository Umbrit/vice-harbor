# Round 79 (Update 79) — v3.58.0 evidence: driving that feels like a real car, what he sees and hears in it, drive-by and radio

Base: v3.57.0 (Update 78, R78). Date: 2026-12-27. Request: (1) a real driving model — torque curve + gears, differential, front/rear tyre grip, weight transfer, damped suspension, grip that breaks into a slide (handbrake turn, held/caught drift, spin, wheelspin launch, burnout on Space + throttle), kerbs/sand/grass/wet changing grip + sound with a bounce over the kerb, breakable bins/fences/signs/awnings/hydrants, damage on wall/car hits, bikes with lean and a rider who moves with it; (2) what he sees and hears — dents/crumpled panels, cracked then shattered glass, wobbling bent wheel, lifted bonnet, engine smoke, dead engine when wrecked, bullet holes that stay on the body; dashboard, wheel that turns, gear + speed, mirrors, seats, door cards from chase and bonnet cams; lagging/swinging chase cam, bonnet cam, cockpit cam (V cycles); engine through gears, tyre squeal, gravel on sand, crash, glass, horn; (3) drive-by (RMB aim, LMB fire out the window, arm out, recoil on the car); radio >= 4 stations with station + track name on the HUD; budget: pooled + capped (caps said), draw calls + triangles at the play camera before and after at beach foot, Ocean Drive street, one inland junction, High and Low, day and night; evidence in `shots/r79`; ship v3.58.0.

## The edits

1. **`public/drive79.js` (new, 59,802 bytes; exports `CAPS79, ENGINE_K, createRound79, dragK79, newVehicleState79, stepVehicle79, surfaceAt79, vehicleParams79`; `createRound79(ctx)` = gameplay module; imported and inited by `public/game.js` after R78, exposed as `__game.r79` / `__game.r79State()`)**:
   - **Driving model (`stepVehicle79`, fixed sub-steps)**: engine torque curve (`ENGINE_K`: torque vs rpm, redline) with **6 gears** (auto up-shift and down-shift with rpm fall on the shift), rev limiter, **differential** (rear-drive axle: engine torque to the rear axle; the rear tyres can spin up when grip runs out), **front and rear tyre grip that differ** (`vehicleParams79`: `gF`, `gR`, peak slip angles, cornering stiffness), grip circle per axle; **weight transfer** (lateral roll `roll` in the turn, longitudinal `pitch`: squat under acceleration, dive under braking), **4-corner damped springs** (`suspensionCorners`), body-relative yaw (`driftDeg`), lat/long velocity in the car frame, `armRel`, `driftPeakDeg`, `launches`, `drifts`, `spins`, `burns`, `kerbHits`.
   - **Surfaces (`surfaceAt79(x, z, wet)` + `surfAt` on the debug API)**: road grip 1.00, pavement 0.94, kerb 0.86, sand 0.60 (gravel flag -> dust tracks + gravel sound), grass, and wet road (from `weather.rain` / `wetness`). Kerb probe: 5 samples from pre to post step position -> `onKerb` flag -> kerb event (`kerbs`), suspension impulse (the car hops) and the kerb sound.
   - **Breakables (22 world objects, `CAPS79.breakables`)**: 6 bins, 5 hydrants, 5 signs, 3 fence panels, 3 shop awnings placed at the R72/R78 street-dressing positions; 2 InstancedMeshes (26 hard instances: 6 bins + 5 hydrants x 2 + 5 signs x 2; 21 soft instances: 3 fences x 3 + 3 awnings x 4), hidden/freed when broken, debris to the pooled debris mesh (48). Driving through one logs `broke:<kind>` and drops `propsLeft`.
   - **Damage (`onCrash` from the wall / car-hit hook in `game.js`)**: impact speed drives **crumple on 4 panels** (`DLR`, `DRR`, bonnet, boot; the panel mesh is pushed in), **glass stage 1 = crack overlay, stage 2 = shattered** (`glass 2`, the white crack web mesh), **bent wheel** (`wheelBendMax` = 1 per car), **bonnet lift** (the bonnet mesh pitches up by `bonnetLift`), **engine smoke** and **engine dead at 100 damage** (`wrecked`), plus pooled debris (`debrisOn`). `bulletHole(car, point, dir)` maps a hit point into car-local coordinates and puts one of 24 pooled hole decals on the nearest body face; `updateHoles()` re-places them every frame from the car's position + heading, so holes stay on the body as the car drives.
   - **Bikes**: the same solver with a two-wheel parameter set: `lean` (bike lean angle into the turn, `physicsInfo().lean`), the rider (13-part figure in jacket, jeans, helmet, visor) posed with the bike, tighter steering, lower top speed; 6 parked bikes keep the R16 positions.
   - **What he sees**: R15 cabin (seats, door cards, dashboard) + **dashboard display** (canvas texture, gear + speed, `dashDisplays 1`), steering wheel turned from the real steer input, **mirrors** (3, dark reflective material); panel dents, crack/shatter overlay, bonnet lift, bent-wheel wobble, engine smoke tied to `vis`.
   - **Cameras (`cameraTick`, V cycles chase -> bonnet -> cockpit -> chase)**: chase camera **behind the car** (never in front), distance 6.6 + 1.8 x speed/40 with a world collision limit, lagged yaw toward heading + drift (`camYaw` eased), **swing** on steering (`swing` eased from steer), FOV opened by speed, shake; RMB look/aim turns the view and swings the camera behind the aim line (`uy` up to 1.3 rad); bonnet camera on the bonnet top ahead of the windscreen; cockpit camera at the driver's seat looking over the wheel, dash and bonnet.
   - **Drive-by**: RMB -> `player.aiming` -> the arm + gun (light sleeve, hand, slide, grip, muzzle flash) appear outside the driver's window at `(W x 0.50, belt + 0.09, L x 0.07)`, aimed along the real look direction (`armRel`); LMB -> `driveByFire()`: 1 round along the camera ray with the gun's ammo, muzzle flash, note `driveby`, and **recoil on the car** (pitch/roll kick + speed scrub); auto-fire loop for automatic weapons.
   - **Caps**: see the caps table below.
   - **Debug API**: `__game.r79.{state, physicsInfo, caps, setCam, cam, cockpit, place, surfAt, props, holes, skid, debris, notes, ...}`; `__game.r79State()`.
2. **`public/game.js`**: R79 import + init after R78 (`__game.r79`, `__game.r79State`, ctx getters); the legacy car physics block runs only when `R79ref.physics()` returns false; `R79ref.onCrash(car, crashSp, hitCar || hitWall)` on wall/car collisions; `updateCamera`: `if (R79ref && R79ref.camera(dt)) return;` and the R15 on-foot camera skipped while a car camera is active; key V -> `R79ref.cycleCam()`; mousedown RMB/LMB drive-by (`driveByFire`, `driveByAuto`); `bulletHole` in the `shoot()` car and police branches; `rpmOverride` in the engine mixer (`R79ref.rpmOf`); radio HUD shows the track name; `APP_VERSION = '3.58.0'`.
3. **`public/sound.js`**: `gravel(vol)` (sand/gravel roll, tied to the gravel surface flag and slip), `kerb(vol)` (kerb thump), `smash(kind, vol)` (bin / hydrant / sign / fence / awning), `glassCrash(vol)` (shatter); engine rpm override so the note follows the R79 gear + rpm; horn (pre-existing, H) kept.
4. **`public/radio.js`**: 3 tracks per station (WAVE 98.5, SUNSET 104.7, VOLT 92.3, NEON 88.1), `trackName()`, `effectiveTrack()` rotates the track every 128 steps (8 bars); HUD `RADIO · <STATION> — <TRACK>` (seen in the shots, e.g. `RADIO · WAVE 98.5 — Neon Coast`).
5. **`public/download/index.html`**: "Update 79 · v3.58.0", new summary paragraph + "Update 79 highlights" list (Update 78 highlights kept as previous), zip bytes refreshed by `r77_page_bytes.py`.

`ref_b` files (round18, round24, round31-35, round39, round23) are untouched. R72-R78 code is untouched apart from the hook points listed above.

## Driving — checked in the play view with real keys

All from the running game (Electron 45.8.2 + SwiftShader, High 1280x720 unless said, `build/research/sc_r79_*.cjs`), real keys / mouse via the harness:

| What | Seen (log) | Shot |
|---|---|---|
| Enter a car (real F) | `r79_car_hi.out` `entered`: `inCar: true`, surf sand, pools 0/240 skid, 0/48 debris, 0/24 holes, 22/22 props | - |
| Torque curve + gears 1->2->3->4 | `drive0` 6.5 km/h g1 rpm 0.54 -> `drive3` 26.4 g1 rpm 1.08 -> `drive6` 47.6 g3 rpm 0.46 (`shifts`: up g2 at 29 km/h, up g3 at 46) -> `drive9` 64.1 g4 rpm 0.75 (up g4 at 61 km/h); down-shifts on the crash (`dir: down`, g3 at 10, g2 at 5 km/h) | - |
| Handbrake turn (real Space + A) | `handbrake0` 62.3 km/h drift 15.5 deg -> `handbrake1` 49.7 km/h **drift 24.8 deg**, roll 0.09, skid 1.0, **skid pool 66 quads** | `handbrake.png` (High, 57 km/h, skid marks behind, body yawed) |
| Drift with skid marks + body roll | `drift0` 70.1 km/h **drift 24.8 deg, roll 0.134**, skid 118 quads -> `drift1` 56.5 km/h drift 35.6 deg, roll 0.135, skid 148 quads | `drift.png` (High, 65 km/h mid-drift on Washington Ave: dark skid arc behind the car, body rolled, dust) |
| Held drift -> spin -> catch | `catch0` 56.0 deg -> 68 -> `catch2` 84.2 deg (spin) -> `catch3` 24.3 deg (D countersteer) -> `catch4` **-11.2 deg (caught)**; totals `drifts 3, spins 1` | - |
| Burnout (real Space + W) | `burnout`: 1.3 km/h, **burn 0.95**, `burns 1`, skid **208 quads** | `burnout.png` |
| Wheelspin launch | `launches 3 -> 5` across the crash loops (rear breaks loose, rear grip < front) | - |
| Kerb bounce + surface | `r79_props_hi.out` `kerb0..5`: car crosses the west kerb -> `kerbs: 1` at (154.4, 31.3) `surf pavement`; notes `kerb kmh 44`, `kerb kmh 24`, `kerb kmh 73` (4 kerb hits); `surfTable`: road grip 1.0, pavement 0.94, **kerb 0.86**, **sand 0.6 gravel: true** | `kerb.png` (car up on the pavement beside a broken hydrant, debris) |
| Sand (grip, dust tracks, gravel) | `sand`: 49.4 km/h, `surf sand`, skid 0.85 (tracks in sand colour) | `sand.png` (High, beach: wide tan sand tracks behind the sliding car) |
| Wet road grip | Node check of the exported `surfaceAt79`: dry road `{name: road, grip: 1.0}` -> wet `{name: wet, grip: 0.74}` (grass 0.68, water 0.35; physics test: wet + steer + throttle from 20 m/s slides to 85 deg in 2 s); in game the wet flag comes from `weather.rain`/`wetness` — no rain run was photographed this round | - |
| Breakables: hydrant, bin | `r79_props_hi.out`: notes `broke:hydrant` (154.2, 32) and `broke:bin` (165.9, 28); `propsLeft 22 -> 21 -> 20`; earlier crash run: `debrisOn 3` | `breakable.png` (High, on the walk by the broken bin), `kerb.png` (broken hydrant debris) |
| Breakables: signs, fences, awnings | same code path (`broke:<kind>`), 26 hard + 21 soft instances in 2 draws; not individually hit in these logs (caps table below) | - |
| Crash into a wall: dents, glass, wheel, bonnet | `r79_car_hi.out`: `crash1_after` dmg 13, **crack 1**, bonnetLift 0.158, **bentWheel 1**, panels `[DLR]`, crashes 1, debris 3 -> `crash2_after` dmg 24, **crack 2, glass 2 (shattered)**, bonnetLift 0.27, **bentWheel 1 (max 1 per car)**, panels `[DLR, boot]`, crashes 2, debris 12, skid pool 240 of 240; `r79_retake.out` `crash1_0`: dmg 23, crack 2, glass 2, bonnetLift 0.27, panels `[DRR, boot]`, crashes 2 | `crash.png`, `crash2.png` (play view behind the car at the facade), **`crash_closeup.png`** (High, on foot 5 m from the wreck: crumpled front, white shattered windscreen web, broken wheel beside the car) |
| Engine dead when wrecked | `wrecked` at damage >= 100 (code); the crash runs reach damage 24, so the wrecked state was not reached in these logs | - |
| Bullet holes stay on the body | `bulletHole()` added to `shoot()`'s `car` and `police` branches (pool 24, car-local, `updateHoles()` follows the car). **Gap:** the on-foot test (`r79_props_hi.out` / `r79_holes_low.out`) fired at the player's own parked car; `shoot()`'s ray tests only traffic cars and active police cars, so `pools.holes` stayed 0 and no hole is visible in `bullet_holes.png` (the shot shows the 5-star response around the wreck) | `bullet_holes.png` |
| Bikes: F on a parked bike, lean + rider | `r79_bike_hi.out`: `near` bike (3.6, 34), real F -> `entered kind bike`; ride W+A on the x=0 street: `leanA` **93 km/h, gear 4, drift 6.3 deg, lean 0.597 rad (34 deg)**, skid 32 quads; the rider moves with the bike | `bike_lean.png` (High, bike leaning hard into the turn with the rider, skid marks) |
| Cameras: V cycles | real KeyV: `chase -> bonnet -> cockpit -> chase` (`cam_bonnet`, `cam_cockpit`, `cam_chase` at 56.8 / 68.7 / 77.7 km/h); chase behind the car and swinging with the drift | `drift.png` (chase), `bonnet.png` (bonnet fills the lower frame, road ahead), `cockpit.png` (High, 45.8 km/h steering left: dashboard, wheel, pillars, roof header, road) |
| Wheel that turns with the steering, gear + speed display | steer input turns the R15 steering wheel; dashboard canvas shows gear + speed; cockpit `cockpit.png` taken steering left (drift 8.7 deg) | `cockpit.png` |
| Mirrors, seats, door cards | R15 cabin + 3 R79 mirrors (dark reflective), seats and door cards seen in the cockpit view | `cockpit.png` |
| Drive-by: RMB aim (camera swings), LMB fire | `r79_db_hi.out`: RMB -> `aim` `arm {aiming: true, out: true, rel: 0.85}`; LMB -> `fire`: `notes` `driveby`, wanted 1, ammo 12 -> 11; arm debug: root (163.51, 1.21, 36.76), gun tip +0.6 m beyond the body side | **`driveby.png`** (High: camera behind-left along the aim, arm + gun out of the driver's window, one star, ammo 11/48) |
| Radio: 4 stations, station + track name | HUD in the shots: `RADIO · WAVE 98.5 — Neon Coast` (`driveby.png`, `drift.png`, `sand.png`, `handbrake.png`); 4 stations WAVE 98.5 / SUNSET 104.7 / VOLT 92.3 / NEON 88.1, 3 tracks each, `effectiveTrack()` rotates the track as it plays (observed `Neon Coast -> Midnight Freeway` in an earlier run of this build) | HUD in the shots |

(Not verified in this round's logs: hitting a moving traffic car or cruiser with a bullet to see a hole stay on it; the `wrecked` state; the kerb/smash/glass one-shot sounds are wired but audio output is not captured; wet-road grip in an in-game rain run — only the exported function check above; hitting a sign, fence or awning.)

## Numbers

Before = **v3.57.0**, after = **v3.58.0** web. Same script as R78 (`build/research/sc_r78_perf.cjs`, `R78_VIEWS=... R78_SHOTS=0 R78_SAMPLES=1`), Electron 45.8.2 + SwiftShader, 1280 x 720, play camera, day 13:00, night 21:36, clear. Numbers are draw calls / triangles of the whole frame (`__game.r21.breakdown().all`). beach_foot + washington (day/night) = v3.57.0, recorded by R78 with the same script/spots/settings (build/logs/r78_after_high.out, r78_after_low.out); street (day/night) = build/logs/r79_before_high.out, r79_before_low.out (v3.57.0 tree, run now). after_* = build/logs/r79_after_{high,low}.out (v3.58.0 tree).

| Tier | View | Time | Calls before -> after | d calls | % | Tris before -> after | d tris | % |
|---|---|---|---|---|---|---|---|---|
| High | beach foot | day | 703 -> 705 | +2 | +0.3% | 1,275,458 -> 1,276,022 | +564 | +0.0% |
| High | beach foot | night | 717 -> 736 | +19 | +2.6% | 1,278,334 -> 1,277,143 | -1191 | -0.1% |
| High | Ocean Drive street | day | 603 -> 568 | -35 | -5.8% | 1,521,633 -> 1,537,239 | +15606 | +1.0% |
| High | Ocean Drive street | night | 574 -> 591 | +17 | +3.0% | 1,527,265 -> 1,462,916 | -64349 | -4.2% |
| High | Washington Ave (inland junction) | day | 615 -> 708 | +93 | +15.1% | 934,016 -> 1,270,664 | +336648 | +36.0% |
| High | Washington Ave (inland junction) | night | 630 -> 710 | +80 | +12.7% | 922,784 -> 1,095,470 | +172686 | +18.7% |
| Low | beach foot | day | 386 -> 388 | +2 | +0.5% | 602,945 -> 603,509 | +564 | +0.1% |
| Low | beach foot | night | 402 -> 397 | -5 | -1.2% | 625,346 -> 618,331 | -7015 | -1.1% |
| Low | Ocean Drive street | day | 289 -> 291 | +2 | +0.7% | 686,563 -> 686,727 | +164 | +0.0% |
| Low | Ocean Drive street | night | 302 -> 306 | +4 | +1.3% | 686,231 -> 688,068 | +1837 | +0.3% |
| Low | Washington Ave (inland junction) | day | 497 -> 467 | -30 | -6.0% | 746,081 -> 625,955 | -120126 | -16.1% |
| Low | Washington Ave (inland junction) | night | 499 -> 483 | -16 | -3.2% | 655,057 -> 639,941 | -15116 | -2.3% |

Same rows **without the crowd peds** (`sub.noCityPeds` of the breakdown, which hides the city peds group; the ped count around a teleport point varies from run to run):

| Tier | View | Time | Calls before -> after | d calls | % | Tris before -> after | d tris | % |
|---|---|---|---|---|---|---|---|---|
| High | beach foot | day | 703 -> 705 | +2 | +0.3% | 1,275,458 -> 1,276,022 | +564 | +0.0% |
| High | beach foot | night | 717 -> 736 | +19 | +2.6% | 1,278,334 -> 1,277,143 | -1191 | -0.1% |
| High | Ocean Drive street | day | 594 -> 557 | -37 | -6.2% | 1,507,413 -> 1,519,859 | +12446 | +0.8% |
| High | Ocean Drive street | night | 569 -> 586 | +17 | +3.0% | 1,519,365 -> 1,455,016 | -64349 | -4.2% |
| High | Washington Ave (inland junction) | day | 600 -> 613 | +13 | +2.2% | 908,186 -> 937,142 | +28956 | +3.2% |
| High | Washington Ave (inland junction) | night | 624 -> 627 | +3 | +0.5% | 913,304 -> 904,196 | -9108 | -1.0% |
| Low | beach foot | day | 386 -> 388 | +2 | +0.5% | 602,945 -> 603,509 | +564 | +0.1% |
| Low | beach foot | night | 402 -> 397 | -5 | -1.2% | 625,346 -> 618,331 | -7015 | -1.1% |
| Low | Ocean Drive street | day | 289 -> 291 | +2 | +0.7% | 686,563 -> 686,727 | +164 | +0.0% |
| Low | Ocean Drive street | night | 302 -> 306 | +4 | +1.3% | 686,231 -> 688,068 | +1837 | +0.3% |
| Low | Washington Ave (inland junction) | day | 457 -> 449 | -8 | -1.8% | 545,114 -> 558,475 | +13361 | +2.5% |
| Low | Washington Ave (inland junction) | night | 468 -> 467 | -1 | -0.2% | 521,926 -> 560,857 | +38931 | +7.5% |

Crowd peds at the inland junction (Washington Ave): high day city peds 15 -> 95 calls (25,830 -> 333,522 tris); high night 6 -> 83 calls; low day city peds 40 -> 18 calls (200,967 -> 67,480 tris); low night 31 -> 16 calls. The R79 build adds 2 instanced draws for the breakable props (26 hard + 21 soft instances) when they are in view, and 1 instanced draw each for the non-empty skid, debris and hole pools; the rest of the Washington Ave difference is the random crowd. The inland junction is where the `washington` view looks along the street with the hydrant, bin and signs.

Parsed copy: `shots/r79/numbers.json`; table in `shots/r79/numbers_table.md`.

Caps (`CAPS79` in `public/drive79.js`):

| Cap | Value | What it covers |
|---|---|---|
| `skidMarks` | 240 | skid mark quads (drift, handbrake, burnout, wheelspin; surface colour) |
| `debris` | 48 | debris pieces (broken props + crash glass) |
| `bulletHoles` | 24 | bullet holes on cars |
| `breakables` | 22 | breakable objects: 6 bins, 5 hydrants, 5 signs, 3 fences, 3 awnings |
| `hardProps` | 26 | hard-prop mesh instances: 6 bins x1 + 5 hydrants x2 + 5 signs x2 |
| `softProps` | 21 | soft-prop mesh instances: 3 fences x3 + 3 awnings x4 |
| `gears` | 6 | forward gears (torque curve, auto up/down) |
| `suspensionCorners` | 4 | damped spring corners per car |
| `crushPanels` | 4 | crumple zones (front L, front R, bonnet, boot) |
| `mirrors` | 3 | mirrors (cabin + door) |
| `dashDisplays` | 1 | dashboard gear + speed display |
| `crackOverlays` | 1 | windscreen crack / shatter overlay |
| `wheelBendMax` | 1 | bent wheels per car |
| `driveByArm` | 1 | drive-by arm + gun |
| `bikeRider` | 1 | bike rider (leans with the bike) |

## Ship checks (v3.58.0)

- **Zip**: `build/out/ViceHarbor-Windows-x64.zip` **223,352,693 bytes (213.0 MiB)** (R78: 223,331,033 -> +21660 bytes), level 6, limit 225 MB, sha256 `ee2a02ee1f6fc05d1d276f1c49f0cc48e46db8bde5c24cd9fb602edfff00fec2` (`build/r77/zipinfo.json`).
- **Download page** https://vice-harbor-75dm0r.freebuff.site/download/ : "Update 79 · v3.58.0", "223,352,693 bytes (213.0 MiB)", "The zip file is 223 MB", "Update 79 highlights" (Update 78 highlights kept as previous); served `/drive79.js` 200 (59,802 bytes), served `/game.js` `APP_VERSION = '3.58.0'`; the temporary upload relay is gone (`/__upload/init` -> 404).
- **Served = built**: the zip downloaded from the site hashes to `ee2a02ee1f6f...fec2` = the built zip (`build/logs/r79_served_sha.txt`).
- **Fresh unzip** `build/r79/fresh/ViceHarbor-Windows-x64` (from `build/out/ViceHarbor-Windows-x64.zip`): `resources/app/web/{game,drive79,sound,radio}.js`, `index.html`, `download/index.html` byte-identical to `public/`; the Linux Electron runner booted that tree (the Windows `.exe` cannot run on this VM).
- **Fresh unzip launch check**: fresh-unzip tree, Low, rc=0 (`build/logs/r79_fresh.out`): boot `ver 3.58.0, tier low, r79 True`; real F -> `inCar True`; W -> gears [(6.5, 1, 0.54), (13.3, 1, 0.6), (19.9, 1, 0.84), (26.4, 1, 1.08), (33.9, 2, 0.81), (41, 2, 0.98)]; Space + A -> 42.2 km/h, drift 17.2 deg, skid 38 quads; crash into the facade -> dmg 14, crack 1, bonnetLift 0.162, bentWheel 1, panels ['boot'], debris 3, crashes 1; RMB + LMB -> arm `{aiming: true, out: true, rel: 0.68, flash: false}`, note driveby, wanted 1, ammo 11; console errors [] (Ready in 28.4s)
- **Real-key checks (High, same build, `build/logs/r79_car_hi.out`, 0 console errors)**: F enter car -> W drive gears 1-2-3-4 (shifts at 29 / 46 / 61 km/h, rpm falls) -> Space + A handbrake turn (drift 24.8 deg, roll 0.09, 66 skid quads) -> W into the facade (dmg 13, crack, bonnetLift 0.158, bentWheel 1, panel DLR; second hit dmg 24, glass shattered, bonnetLift 0.27, panels DLR + boot) -> RMB + LMB drive-by (arm out, note `driveby`, wanted 1); KeyV cycles bonnet / cockpit / chase; bike F + W + A lean 0.597 rad.
- Logs: `build/logs/r79_*.out`; shots in `shots/r79/`: `handbrake.png`, `drift.png`, `burnout.png`, `bonnet.png`, `cockpit.png`, `driveby.png`, `crash.png`, `crash2.png`, `crash_closeup.png`, `sand.png`, `kerb.png`, `breakable.png`, `bullet_holes.png`, `bike_lean.png` (all High 1280x720 play camera).

## What Amrit must do on Windows

The Windows `.exe` cannot run on this Linux VM, so the packaged app was not launched here; the fresh unzip was booted from the zip's web tree on Linux (the same `resources/app/web` files, byte-identical to `public/`). On Windows:

1. Download the zip from the download page (Update 79 · v3.58.0); check its SHA-256 against `launch.json` (`built_sha256` = `served_sha256`).
2. Unzip, run `ViceHarbor.exe`, start a game, check the version reads v3.58.0.
3. Smoke test with real keys: walk to a car, F, W to drive (gears change on the HUD, rpm falls), Space + A for a handbrake turn, Space + W for a burnout, drive into a wall (dents, cracked then shattered glass, bonnet lift, bent wheel), V for bonnet and cockpit views, RMB aim + LMB fire out of the window, R for the next radio station (station + track name on the HUD), drive over a kerb, onto the sand, and through a bin / hydrant / sign; find a parked bike, F, ride and lean with A / D.
4. Shoot a traffic car or a police cruiser (not your own parked car) and check the holes stay on its body as it drives.
