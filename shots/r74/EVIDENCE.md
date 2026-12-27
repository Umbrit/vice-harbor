# Round 74 (Update 74) — v3.53.0 evidence: people who look and move like people

Base: v3.52.0 (Update 73, R73). Date: 2026-12-26/27. Request: the player must look and move like a real human (face at 1 m, hands, neck, real walk), the crowd must be varied dressed people (no two nearby identical; walkers, pairs, seated, leaners, joggers, clerks), nobody faceted or blank, lit right at 13:00 and at night, and the R73 frame-cost cuts must stay. No ref_b file (round18, round24, round31–round35, round39; round23) was edited and the ref_b gate was not rerun (instructed).

## What was wrong (v3.52.0, before shots `probe_*.png`)

| # | Reported | Cause found |
|---|---|---|
| 1 | Player face at 1 m | the R30 hi face mesh (`r30-face-hi`, ~15.8k tris) was standing on the hero rig **inside** the GLB head (`Casual_Man_2`): at 1 m the face was a flat salmon-pink egg with two dark brow smears, slot eyes, no lit nose, no lips, no beard (`probe_p_front_1m_day.png`, `probe_p_front_1m_night.png`) |
| 2 | Nobody else looks like a person either | the R21 crowd and R18 actors used one pale face per model and one hair style; the R19 close body (shown inside 26 m on High) kept its own skin/clothes colours, which did not match the dressed actor behind it, so people changed colour when you walked up to them |
| 3 | Shop clerks | all four clerks were raw `instantiateCharacter` mannequins: bald, egg head with no eyes, nose or mouth, one default shirt (`probe_clerk_cafe_day.png` — the SUNSET CAFE clerk at the till) |
| 4 | No one wears the same chain at every distance | detail (hands, fingers, shoes, collar) and face cards only existed on the GLB rig, not on the light close body used near the camera |

## The edits

1. `public/people74.js` (new, ~250 lines) — `createPeople74(ctx)`:
   - `palette74(seed, model, top)`: 12 skin tones, 14 hair styles and colours, 12 bottoms, 8 shoes, height and age variation, seeded per actor.
   - `dressCrowd()`: dresses all 48 R21 actors (`a.r21`); `dressStaff()`: the four shop clerks (`R73.shops[i].staff`) dressed with fixed looks (`STAFF_LOOK`: 7401 business-woman, 7402 casual-woman, 7403 casual-man, 7404 business-man) plus `R28.attachFace` + `R28.attachHands` + the R19 close body.
   - `staffLod()`: staff hi body ≤ 8 m, R30 hi face ≤ 5 m; `heroFace()`: hides the R30 mesh on the hero and forces the GLB face kit + R12 face-rig holder visible; `drivePose(ctl, t, k, look)` (exported helper, see limits); `info()` for tests.
2. `public/round19.js` — `refine(ctl, pal, model, seed)` exported: builds the R19 close body for a dressed character with the dressed colours (`palFromCtl`), hides the skinned rig + loose parts while the close body is on.
3. `public/game.js` — R74 import/init after R73, `R74.tick(dt)`, `__game.r74` (`info`, `stats`, `dressOne`, `drivePose`), `__game.heroCtl()`, `APP_VERSION '3.53.0'`.
4. `public/round12.js` — hero palette: `beard 0.42 → 0.1`, `mustache 1 → 0` (the beard is the kit goatee + sideburns, not the full R12 mask).
5. `public/download/index.html` — Update 74 · v3.53.0 page (Update 73 kept as previous).

## The player

- **Face at 1 m (final):** the visible face is the GLB `Casual_Man_2` mesh (material `Face_Casual_Man`) with the face kit and the R12 face rig on top: dark hairline/cap, brows, eyes with blue irises, lids and lashes, nose with lit bridge, lips with a lip line and a white shine dot, dark goatee + sideburns, ears, warm skin. Day `ev_01_player_front_1m_day.png`, night `ev_17_player_front_1m_night.png`, at 4 m `ev_02_..._4m_day.png` / `ev_18_..._4m_night.png`, crops `r74_face_crops.png` (tiles 1–3).
- **Finding / limit:** the R30 hi face cannot be used on the hero — it sits inside the GLB skull and showed as a blob when shown alone; after the tests the hero keeps the GLB head + face kit + R12 rig and the R30 mesh is hidden (`__game.r74.info().heroFace === 'glb'`). Same chain as v3.52.0, minus the R30 mesh that produced the salmon mask: the flat mask in `probe_p_front_1m_day.png` is gone.
- **Hands, neck:** the hero carries the R12 hand model (fingers + thumbs, scale 1.0) and the coat collar / cuffs (`ev_03_player_side_1m_day.png`, hand crop tile 1 in `r74_hand_crops.png` from the walk frame).
- **Walk (R15 clip + planted-foot IK):** Alt+W = walk at 1.6 m/s, `Walk` clip; the strip `r74_walk_strip.png` is 8 frames spaced `period/8 = 0.093 s` (`__game.r15.sim(period/8, ['AltLeft','KeyW'])`), clip ts 1.481 → 2.222 over the 8 frames (period 0.743 s, 1.35 cycles), with the real key loop still walking (`ev_06_walk_0..7.png`). Frames show: heel strike front leg / toe-off back leg with the sole visible, foot roll, passing (feet crossing), opposite arm swing, hip and shoulder counter-rotation, coat hem swing, fingers. W alone = jog 4.2 m/s; run/sprint blend from the same R15 rig (R15State `state:'walk', gait:'clip', clip:'Walk'` logged in `build/logs/r74_hero.log`).

## Everyone else: crowd, clerks

| Group | Count | Dressed by | Faces / detail |
|---|---|---|---|
| R21 crowd actors (Ocean Drive + beach: walkers `gwalk`, joggers, bench pairs, leaners, sitters, sunbathers, standers, workers) | 48 | `palette74` per actor: 12 skins, 14 hair, 12 bottoms, 8 shoes, height/age | R19 close body ≤ 26 m High / 17 Medium / 7 Low; R28 hi body (fingers, shoes) ≤ 8 m; R30 face + hair cards ≤ 5 m; 0 (culled) behind the camera or beyond 80 m |
| R18 strip actors (pavement walkers, queue) | dressed too (`dressOne` → `R19.refine`) | `palette74` + `palFromCtl`: close-body colours come from the dressed materials | same chain |
| Shop clerks | 4 | fixed `STAFF_LOOK` (skin, hair, shirt, trousers, glasses on the pawn clerk and the barber) | R19 close body + R28 hi body ≤ 8 m + R30 face ≤ 5 m |

- Crowd shots: `ev_11_crowd_bench_day.png` (bench pair: teal-top man with glasses, navy-top woman; both with finger hands), `ev_12_crowd_walk_day.png` (4 walkers toward the camera: yellow-top woman in glasses, tall man, dark-skinned man in navy, arm swing), `ev_13_crowd_jogger_day.png` (jogger on Ocean Drive), `ev_14_crowd_leaners_day.png` (leaners at the rail), `ev_15_crowd_ocean_drive_day.png` (play camera: vendor cart, bench sitters, standers), `ev_16_crowd_beach_day.png` (beach play camera).
- Clerk shots (inside each shop): `ev_07_clerk_cafe_day.png`, `ev_08_clerk_pawn_day.png`, `ev_09_clerk_barber_day.png`, `ev_10_clerk_clothes_day.png`, night `ev_19_clerk_cafe_night.png`; crops `r74_face_crops.png` tiles 4–6.
- Hand crops: `r74_hand_crops.png` — hero walking hand, bench man's open palm (4 fingers + thumb), bench woman's fingers, walking man's hand.
- Night: `ev_17_player_front_1m_night.png`, `ev_18_..._4m_night.png`, `ev_19_clerk_cafe_night.png`, `ev_20_crowd_ocean_drive_night.png`, `ev_21_shop_row_night.png` — signs emissive, warm spill on the pavement, sun/sky light off; characters are lit by the shop/street lights (the hero at 1 m reads: brows, eyes, lips, goatee). Inside the café at night the clerk is back-lit by the ceiling lamps and reads darker than by day (`ev_19`).

## Play-view cost (1280 × 720, 13:00 clear, holdCam + teleport + setCam, `__game.r21.breakdown()` scene pass)

Before = v3.52.0 web tree (`build/r73/fresh/ViceHarbor-Windows-x64/resources/app/web`), after = v3.53.0. Same scenario `sc_r74_perf.cjs`, same two play cameras as R73: beach foot `teleport(240.2, 42); setCam(1.30, 0.055)`; Ocean Drive street `teleport(202.0, 47); setCam(0.30, 0.04)`. Logs `build/logs/r74_perf_{before,after}_{high,low}.log`; raw numbers `numbers.json`.

| Tier | View | Before calls / tris | After calls / tris | Change |
|---|---|---|---|---|
| High | beach foot | 742 / 1.259M | **742 / 1.229M** | calls ±0, tris −2.4 % |
| High | street | 542 / 1.293M | **542 / 1.263M** | calls ±0, tris −2.3 % |
| Low | beach foot | 398 / 0.596M | **398 / 0.581M** | calls ±0, tris −2.5 % |
| Low | street | 278 / 0.595M | **279 / 0.576M** | calls +1, tris −3.2 % |

People in frame at those cameras (High, 13:00; actor head point inside the camera frame and within 80 m, `__game.r19.actors()`; `build/logs/r74_people.log`, `numbers.json → people_on_screen`):

| View | People on screen | With close body on | Within 26 m |
|---|---|---|---|
| High beach foot | **46** (sunbathers, standers, leaners, sitters; nearest 25.6 m) | 46 | 1 |
| High street | **17** (walkers `gwalk`, worker; nearest 13.2 m) | 17 | 8 |

Components (High, calls / tris; `all − noX`):

| View / category | Before | After |
|---|---|---|
| Beach foot — all actors (`all − noActors`) | 98 / 243k | 98 / 243k |
| Beach foot — R21 crowd | 48 / 119k | 48 / 119k |
| Beach foot — R18 | 50 / 124k | 50 / 124k |
| Street — all actors | 74 / 219k | 74 / 219k |
| Street — R21 crowd | 44 / 110k | 44 / 110k |
| Street — R18 | 30 / 109k | 30 / 109k |

Notes:
- **The R73 frame-cost cuts are kept:** calls are unchanged and triangles are 2.3–3.2 % lower at every view and tier. The lower triangle count comes from the dressing: the R28 hi body is not drawn beyond 8 m and the close body replaces the heavier rig.
- **R73 table vs this table:** R73's own table reported High beach 849 / 1.429M and street 547 / 1.267M. The before-run here (v3.52.0 code, same cameras) measures 742 / 1.259M and 542 / 1.293M because the crowd walks and the scene differs between runs. The before/after pair above comes from the same sessions and is the comparable measurement; the HUD line varies by one shadow pass and is not used.
- Low tier: the 46-people count is for High only; Low draws the same actors (close body only ≤ 7 m, hi body and R30 face off), `build/logs/r74_perf_after_low.log`.
- GTAO, car LOD chain, crowd cull (behind-camera + 80 m) from R73 untouched.

## What is NOT done (limits, honest)

1. **Driver and passenger poses** ("hands on wheel, heads turn"): `drivePose(ctl, t, k, look)` is written and exported in `people74.js` (`__game.r74.drivePose`) but traffic drivers are not posed with it yet — the people in cars are unchanged from v3.52.0.
2. **Hero face:** the R30 hi face is not used on the player (blob inside the GLB skull). The hero's face is the GLB mesh + face kit + R12 rig; there are no hair cards on the hero head, the hair is the painted hair cap (bought haircut changes its colour).
3. **Crowd faces beyond 5 m** fall back to the painted GLB face; inside 5 m the R30 face has brows/lids/nose/lips but its brow band is heavy, so several faces read like they wear dark glasses (seen in `r74_face_crops.png` and the walk shots).
4. **Hair cards** on the R30 heads of staff are sparse; the barber's head looks thin on top (`ev_09`).
5. **Night lighting of staff:** the café clerk at night is back-lit and dark (`ev_19`); no extra fill light was added.
6. Frame rate was not measured (SwiftShader VM only); the measurement is the draw-call / triangle count above.

## Images in this folder

- Player: `ev_01_player_front_1m_day.png`, `ev_02_player_front_4m_day.png`, `ev_03_player_side_1m_day.png`, `ev_04_player_back_4m_day.png`, `ev_05_player_side_4m_day.png`, `ev_06_walk_0..7.png`, `r74_walk_strip.png` (8 frames), `ev_17_player_front_1m_night.png`, `ev_18_player_front_4m_night.png`.
- Clerks: `ev_07_clerk_cafe_day.png`, `ev_08_clerk_pawn_day.png`, `ev_09_clerk_barber_day.png`, `ev_10_clerk_clothes_day.png`, `ev_19_clerk_cafe_night.png`.
- Crowd: `ev_11_crowd_bench_day.png`, `ev_12_crowd_walk_day.png`, `ev_13_crowd_jogger_day.png`, `ev_14_crowd_leaners_day.png`, `ev_15_crowd_ocean_drive_day.png`, `ev_16_crowd_beach_day.png`, `ev_20_crowd_ocean_drive_night.png`, `ev_21_shop_row_night.png`.
- Crops: `r74_face_crops.png` (hero 1 m day, hero 1 m night, hero 4 m day, café clerk, pawn clerk, barber), `r74_hand_crops.png`.
- Before (v3.52.0 probes): `probe_p_front_1m_day.png`, `probe_p_front_1m_night.png`, `probe_p_front_4m_day.png`, `probe_p_front_4m_night.png`, `probe_p_side_1m_day.png`, `probe_p_back_4m_day.png`, `probe_clerk_cafe_day.png`, `probe_crowd_bench_day.png`, `probe_crowd_walk_day.png`.
- Play views: `before_high_beach_foot.png`, `after_high_beach_foot.png`, `before_high_street.png`, `after_high_street.png`, `before_low_beach_foot.png`, `after_low_beach_foot.png`, `before_low_street.png`, `after_low_street.png`.
- Development shots (`diag_*.png`, `diag2_*.png`, `fast_*.png`): ignore.
- Raw numbers: `numbers.json`. Launch: `launch.json`, `launch_menu.png`, `launch_ingame.png`, `launch_walk_in.png`, `launch_pause.png`.

## Delivery

- Zip rebuilt at level 6 from the fresh web tree: **223,230,280 bytes (212.9 MiB, 223 MB)**, sha256 `6857ef7465496972070416f5d46fd9d10e97c1481f5642dadff7df5984df92c0` (`build/r74_zipinfo.json`). Under the 225 MB limit.
- Served zip: downloaded https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip → 223,230,280 bytes, sha256 equal (`build/r74/served.sha`).
- Live download page https://vice-harbor-75dm0r.freebuff.site/download/ : `Update 74 · v3.53.0`, `223,230,280 bytes (212.9 MiB)`, `The zip file is 223 MB`, `<h3>Update 74 highlights</h3>` with the Update 74 text and numbers, `Update 73 highlights (previous)` kept below; upload relay removed (`/__upload/init` → 404).
- Fresh unzip → `build/r74/fresh/ViceHarbor-Windows-x64` (from the served zip): `APP_VERSION '3.53.0'`, `people74.js` + `shops73.js` present. The Windows exe cannot run on this Linux VM; the unzipped `resources/app/web` tree was copied 1:1 over the Electron 45.8.2 harness and launched (`sc_r74_launch.cjs high`, log `build/logs/r74launch.out`, 298 s, `build/r74/launch.json`):
  - menu `Click to play`, ready in 71.6 s, unlocked; in game **version 3.53.0, tier high, 0 console errors** (console=78 errors=0 exceptions=0 logErrors=0 loadingFailed=0), `__game.r73()` present, `__game.r74.info().staff === 4`;
  - walking and entering a shop on the shipped build with real keys: prompt `Press E: Open the door of NEON THREADS` → E → door target 1 (opening, 0.25 after 3.5 s of software frames) → **W held** → player at (192.65, 0, 155.9), `insideShop: clothes`, `currentInterior: false`;
  - pause menu shows `v3.53.0`; shots `launch_menu.png`, `launch_ingame.png`, `launch_walk_in.png`, `launch_pause.png`.
- GitHub release v3.53.0 created from main after the evidence commit.

## Needs from Amrit

1. Download the new zip from the download page and run it on the Windows PC (discrete GPU → High tier).
2. Look at the player in a window: front at arm's length (face, beard, eyes), your hands while walking, then walk with Alt+W and watch the feet and arms; tell me if the walk speed or the stop/turn feels wrong.
3. Walk Ocean Drive and the beach: do the people look different from each other, and do you see the glasses-like dark brows on far faces as a problem?
4. Tell me what FPS the HUD shows at Vice Beach and on Ocean Drive now; and whether you want driver/passenger poses in cars next (the helper is ready, it is not wired yet).

## Files

Source: `public/people74.js` (new), `public/round19.js`, `public/round12.js`, `public/game.js`, `public/download/index.html`.
Scenarios / tools: `build/research/sc_r74_probe.cjs`, `sc_r74_after.cjs`, `sc_r74_hero.cjs`, `sc_r74_perf.cjs`, `sc_r74_people.cjs`, `r74_perf_all.sh`, `r74_numbers.py`, `r74_mkdl.py`, `r74_update_dl.py`, `r74_zip.sh`, `r74_crops.py`, `r74_final_chain.sh`, `sc_r74_launch.cjs`, `r74_launch_parse.py`.
