# Round 75 (Update 75) — v3.54.0 evidence: Ocean Drive as a real city street

Base: v3.53.0 (Update 74, R74). Date: 2026-12-27. Request: make Ocean Drive read like a real city street at the play camera — traffic that behaves (marked lanes, correct side, gaps, slows for the corner and for the player, no overlaps or pavement mounting, several car models, drivers and passengers with hands on the wheel and heads that turn), close-up car quality (panel gaps, chrome, badges, tyre sidewalls, alloys, wipers, mirrors, seats/dash through glass, brake lights and headlights that come on, a real dark shadow under the body), and a dressed street that holds at 13:00 and at night (asphalt grain and patches, toned lane lines and crossings, kerbs and gutters, slabs, drains, manholes, hydrants, bins, benches, bus shelter, parking meters, traffic signals, readable signs, poles and wires, kerbside planting, readable lit shop signs and awnings) — plus the two R74 blems: the brow band that read as sunglasses and the barber's thin hair. Keep every R72/R73/R74 gain and the R73/R74 cost level. No ref_b file (round18, round24, round31–round35, round39; round23) was edited and the ref_b gate was not rerun (instructed).

## What was wrong (v3.53.0)

| # | Reported | Cause found |
|---|---|---|
| 1 | Traffic not behaving | R18 movers were single cars on two fixed x lanes with a fixed speed; the R21 zebra queues were static and one box van was double-parked in the driving lane at (199.9, 66); no gap model, no reaction to the player |
| 2 | Close-up cars read as toy shells | R70-style cars had no plates, badges, shut lines, handles, wipers; 6 crude R10 box vans were on the strip; no contact shadow (cars looked like they floated) |
| 3 | Street fabric thin | Only R18 lane paint (flooded white, 0xffffff) and slab boxes; no hydrants, bins, meters, planters, drains, manholes, poles, signals, readable street name / speed signs, no lit shop names, R73's shop-row road was a flat dark slab |
| 4 | R74 blem: crowd brows read as sunglasses | R74 atlas brow panel base `#b4b4b4` with 340 near-opaque strokes; `browW = 0.0034 / 0.0050 m` constant to the edges, material multiplied 0.80–1.0, so the brow was a solid black strip at 5 m |
| 5 | R74 blem: barber's thin hair | barber palette used `lowCrop: true` and the hair builder had 9 rings, hairline +0.010, lift 0.0040–0.0088, seeded scalp gaps |

## The edits

1. `public/street75.js` (new, ~620 lines) — `createStreet75(ctx)`:
   - **Traffic**: adopts all `r18 === 'moving'` cars (15) and the R21 zebra-queue cars (`r18 === 'queue' && r18Queue`, 6, checked within 0.6 m of lane x 200.35 / 205.05; the R21 kerbside car at 197.95, 88.6 is left to R21). IDM-style lane model per lane (centres 200.35 southbound, 205.05 northbound; wrap z −31..168 done in the R75 write-back so R18 LOD rules stay intact), gap to the car ahead, standstill gap 2.4 m, hard clamp 1.7 m, corner slow to 2.2 m/s over the last 22 m, constant-deceleration stop behind the player / a stopped car / pedestrians on the crossing, resume when the way is clear. Brake lamps (`0xff2a20`) lit when braking or stopped, head lamps warm at night, wheels roll, indicators hidden. `R75.state()/carAt()/step()/place()/freeze()` for tests.
   - **6 box vans swapped** (`swapVan`, 2 moving + 4 parked, R10 vans on the strip → GLB sedan / sports / supercar); the R21 queue van at (205.05, 101.8) → `sedan-beige`; the double-parked van at (199.9, 66) → `sedan-beige` at the kerb gap (197.95, 88.6) in `round21crowd.js`.
   - **Drivers and passengers** (`buildOccupants`): built when the car is in near LOD (≤ 7 m, High/Medium/Ultra): head (hair cap, eyes, brows, nose, mouth, ears), torso, shoulders, arms to the wheel with hands and grips on the rim, lap, neck; passenger in about half the cars (on the right, arms on the lap); heads turn toward the player within 10 m and scan otherwise. The GLB `supercar` slot is the open roadster: heads sit above the low screen (`openTop`) so the seated poses are visible.
   - **Close-up kit** (`buildKit`): front and rear plates (mount, face, 5 glyph blocks, blue state strip, amber bolt), badge + two chrome grille bars (sedan bodies), door shut lines, chrome handles, wipers, antenna (sedan bodies); the roadster gets plates + badge only. Shown for the nearest N cars within 9 m: High 2, Medium 1, Low 0, Ultra 3.
   - **Contact shadow**: one InstancedMesh (max 30) radial-gradient ellipse 1.52W × 1.16L at y 0.096, opacity 0.78, cars within 45 m.
   - **Street fabric**: 2 merged vertex-colour chunks with an atlas material (z < 100 and z ≥ 100, visible within 46 m High / 36 m Low and camera x 192..214; 1 draw call each): hydrants, bins, parking meters, planters with bushes, drain grates, manholes, poles with plates, traffic signals, striped awnings + valances on the four R73 shop fronts. Emissive sign mesh (atlas map + emissiveMap, intensity 0.04 + night × 0.62, ≤ 70 m): street-name plates OCEAN DRIVE / PALM WALK / COLLINS AVE / BEACH WALK, speed-limit 30, P 2 HR, BUS 24, PED XING, and the shop names on the awnings. Beacon lamps (amber lens, flashing, ≤ 55 m) at the two crossings z 24 / 86. Road paint in the shop row (double yellow, white edge lines, ticks). R73 shop-row road overlay (`r75-road73`, 1 call, only near the shop row): grained asphalt 512×256 canvas texture, repeat 1 × 4.2, low-alpha patches, tar seams, cracks. R18 `r18-lines-white` toned at init: colour 0xb4b0a4, roughness 0.82.
2. `public/life.js` — R74 blem fixes: brow atlas panel base `#d6d6d6` + 300 lighter value-varied strokes; `browW = female ? 0.0024 : 0.0031`; brow colour lerped from brow hair toward skin (0.20 + 0.52·tB^1.4 + 0.30·(1 − browIn)), taper at both ends; hair builder `const full = !!pal.fullHair` → NR2 12, hairline −0.040, lift 0.0082 + 0.0068, no seeded gaps, 3 extra top/side rows and sideburns.
3. `public/people74.js` — `pal.fullHair = false` default, `'fullHair'` in the override list, barber `{ hair: 0x191410, bald: false, lowCrop: false, fullHair: true }`.
4. `public/round21crowd.js` — queue van → global sedan, double-parked van → kerb sedan (above).
5. `public/game.js` — R75 import/init after R74, `R75.tick(dt)`, `__game.r75`, `__game.r75State()`, `APP_VERSION = '3.54.0'`.
6. `public/download/index.html` — Update 75 · v3.54.0 page (Update 74 kept as previous).

## Traffic behaviour (measured, `build/logs/r75_dev2.log`, `r75_dev3.log`)

| Test | Result |
|---|---|
| T1 free flow, 60 s, every tick | min gap 5.96 m (model 6.4 m), speeds 2.2–8.6 m/s, lane deviation 0.0 m, 3300 brake samples, 0 overlaps (later 15 movers + 6 queue cars: T_flow min gap 6.42 m) |
| T2 player standing in lane 0 at (200.35, 60) | closest bumper to player 2.97 m, speed when stopped 0.0 m/s, 0 contacts, queue gaps 2.29 / 2.29 / 2.42 m, brake lights on |
| T3 player leaves | speeds recovered to 6.4–8.2 m/s within 4 s; corner zone still 2.2 m/s |
| Corner slow | 2.2 m/s over the last 22 m before the wrap |
| Fleet | 15 R18 movers + 6 R21 queue cars = 21 OD cars; 6 GLB models: supercar (open roadster), sports-black, taxi, sedan-luxury, sedan-blue, sedan-beige |

## Play-view cost (1280 × 720, 13:00 and 21:36 clear, holdCam + teleport + setCam play cameras, `__game.r21.breakdown()` scene pass, Electron 45.8.2 + SwiftShader)

Before = v3.53.0 web tree (`build/r74/fresh`), after = final v3.54.0 web, same harness and script (`sc_r75_perf.cjs`). Numbers are draw calls / triangles of the whole scene pass.

| Tier | View | Time | Calls before → after | Δ calls | Triangles before → after | Δ tris | Cars on screen before → after | Actors shown (crowd + R18) |
|---|---|---|---|---|---|---|---|---|
| High | beach, on foot | 13:00 | 742 → **707** | −35 (−4.7%) | 1.229M → **1.302M** | +73.2k (+6.0%) | 16 → 13 (4 OD + 9 parked) | 49 → 49 |
| High | Ocean Drive street | 13:00 | 550 → **516** | −34 (−6.2%) | 1.275M → **1.497M** | +221.8k (+17.4%) | 15 → 14 (6 OD + 8 parked) | 25 → 25 |
| High | beach, on foot | 21:36 | 780 → **743** | −37 (−4.7%) | 1.309M → **1.323M** | +14.4k (+1.1%) | 17 → 13 (4 OD + 9 parked) | 49 → 49 |
| High | Ocean Drive street | 21:36 | 573 → **610** | +37 (+6.5%) | 1.258M → **1.495M** | +237.3k (+18.9%) | 14 → 13 (5 OD + 8 parked; 1 near car with kit and driver) | 25 → 25 |
| Low | beach, on foot | 13:00 | 398 → **384** | −14 (−3.5%) | 0.581M → **0.589M** | +7.6k (+1.3%) | 9 → 7 (6 OD + 1 parked) | 13 → 13 |
| Low | Ocean Drive street | 13:00 | 278 → **263** | −15 (−5.4%) | 0.580M → **0.648M** | +68.6k (+11.8%) | 9 → 7 (2 OD + 5 parked) | 10 → 10 |
| Low | beach, on foot | 21:36 | 405 → **395** | −12 (−2.5%) | 0.594M → **0.626M** | +32.8k (+5.5%) | 10 → 7 (6 OD + 1 parked) | 13 → 13 |
| Low | Ocean Drive street | 21:36 | 305 → **293** | −12 (−3.9%) | 0.622M → **0.611M** | −10.6k (−1.7%) | 8 → 6 (1 OD + 5 parked) | 10 → 10 |

- Cars on screen = strip cars (x 186..218) with a visible group inside the camera frustum within 80 m (frustum test f > 0.45); parked R18 cars and the OD flow are split out in `numbers.json` (`carsOD`, `carsParked`, `carsNearFull`, `kitOn`, `drvOn`).
- Actors shown = `breakdown().visCrowd + visR18` (R21 crowd + R18 walkers with a visible group); the projection-based in-frame count from the R74 people scenario at the same beach camera was 46 (High) on v3.53.0 and the actor set is unchanged (R75 adds no people). The `peopleOnScreen` field inside the perf script reads 0 in both builds (the mapped `r19.actors()` list has no group handle) — recorded here so the zero is not misread.
- Reading: draw calls are **below** v3.53.0 at every day view and at Low night (the 6 box vans that cost ~15 calls each are now 1–3-call GLB bodies); the High night street view is +37 calls (lit head lamps, emissive signs, kits/driver on the near car). Triangles are +1% to +19% higher: the GLB replacement bodies and the near-LOD flow are denser than the old vans (`noCars` delta at street High: 78 calls / 633k tris vs 108 / 407k before). Net: same cost level as R73/R74, slightly lower calls, ≤ +19% triangles.
- `shots/r75/numbers.json` holds the full breakdown per view (components for actors, cars, parked R18, queue, crowd, R18 actors, GTAO pass), the delta table, caps, traffic tests and limits (`build/r75/numbers_full.json` is the untrimmed copy).

### Distance caps and LOD chain (R75 additions)

| Element | Cap / LOD |
|---|---|
| OD traffic | 21 cars driven across the strip, wrap z −31..168; R18/R21 LOD rules unchanged (near full ≤ 26 m High, shells up to 95 m, Low shells only) |
| Drivers / passengers | near LOD only: High / Medium / Ultra, car within 7 m; High shows near parts on the 2 nearest cars |
| Close-up kit | nearest cars within 9 m: High 2, Medium 1, Low 0, Ultra 3 |
| Contact shadows | cars within 45 m, one InstancedMesh, max 30 instances |
| Street fabric chunks | 2 chunks (z < 100, z ≥ 100): ≤ 46 m High / Medium / Ultra, ≤ 36 m Low, camera x 192..214; 1 draw call each |
| Sign atlas (emissive) | ≤ 70 m; emissive 0.04 day, 0.66 night |
| Beacon lamps | ≤ 55 m, alternate flash |
| R73 road overlay | same rule as fabric chunk z ≥ 100 (only near the shop row), 1 call |

## Evidence shots (`shots/r75/`, 1280 × 720, High, final web)

- Play cameras (HUD on, 13:00 and 21:36): `ev_play_beach_day.png`, `ev_play_street_day.png`, `ev_play_beach_night.png`, `ev_play_street_night.png`; perf-run twins `after_high_*.png`, `before_high_*.png` (same cameras, v3.53.0 vs v3.54.0).
- Traffic from the pavement and from the road: `ev_pave_day.png`, `ev_pave2_day.png` (west kerb, traffic + queue), `ev_road_day.png` (standing in the road), `ev_traffic_day.png` (from the crossing), night `ev_n_road.png`, `ev_n_traffic.png`, `ev_n_pave.png`.
- Car close-ups: `ev_car_front.png`, `ev_car_rear.png` (parked taxi: plate, badge, chrome grille bars, amber indicators, shut lines, handles, wipers, alloys, contact shadow, hydrant, kerb, slabs), `ev_odcar_front_day.png`, `ev_odcar_rear_day.png`, `ev_driver_side.png` (OD roadster frozen in lane 0: plate, shut line, handle, mirror, wing, roll hoop, driver and passenger seated behind the screen), night reversing pair `ev_n_brake_rear.png` (roadster stopped behind the player, brake lamps lit, tail lamps, rear plate) and `ev_n_brake_front.png` (head lamps lit, front plate, light on the road).
- Street fabric crops `r75_crops.png`: lane line + crossing (`ev_laneline.png`), kerb + gutter + drain + slabs (`ev_car_front.png`), hydrant on the pavement (`ev_hydrant.png`), shop signs + awnings at night (`ev_n_shop_sign.png`). Related full views: `ev_sign.png` (OCEAN DRIVE / COLLINS AVE plates, 30 sign, beacon housing), `ev_shops_day.png` and `ev_n_shops.png` (shop row with the road overlay, awnings, meters, planter, drains), `ev_crowd5m.png` (pavement furniture, cars passing).
- R74 blems: `r75_faces.png` — R74 barber (thin flat cap, thick brow bars) vs R75 barber (full hair, thin brows), crowd at 5 m, seated face at 2 m (eyes read as eyes); full shots `ev_barber.png`, `ev_crowd5m.png`, `ev_face2m.png`.

## Honest limits

- Drivers and passengers only exist on near cars (≤ 7 m, High and up, the 2 nearest on High): at play-camera distance the flow is shell LOD without occupants.
- Occupants read best in the open roadster (`supercar` slot): closed GLB bodies keep their original milky windscreen glass, so occupants behind it are faint.
- The flow keeps to its two lanes: no lane changes, no turns, no junction traffic (R18/R21 scenery stays as is). The IDM looks at the player, other cars and crossing pedestrians, not at parked R18 cars.
- The pale vertical bar at the top-right of some north-facing day photo shots is the game's existing sky/sun glare sprite (v3.53.0 has it too; absent at night and in south-facing views; a DOM probe found no element there and a MutationObserver holding every other DOM node at opacity 0 does not remove it). Not UI, not a R75 object.
- Photo shots hide the 2D UI by setting opacity 0 / visibility hidden on every DOM node except the GL canvas; play-camera shots keep the normal HUD.
- `ev_n_brake_*.png` and the perf `after_*`/`before_*` screenshots were taken on the same code path as the final web; the final fresh-unzip launch is verified separately (`launch.json`, `shots/r75/launch_*.png`, `build/logs/r75launch2.out`).
- ref_b files untouched, ref_b gate not rerun (instructed).

## Delivery (v3.54.0, 2026-12-27)

- Zip: `ViceHarbor-Windows-x64.zip` 223,248,282 bytes (212.9 MiB, 223 MB), sha256 `d347dd47a36f9c662b3daec6e1575831e3280ca49e4697a885a21e3e0af10cfd`; Electron 45.8.2.
- Site: https://vice-harbor-75dm0r.freebuff.site/download/ shows "Update 75 · v3.54.0", 223,248,282 bytes (212.9 MiB), zip 223 MB; the served zip sha256 equals the built sha256; the upload relay is removed (POST /__upload/init -> 404).
- Fresh unzip (`build/r75/fresh` from the served zip) launched 1:1 in the Electron harness: v3.54.0, High tier, 0 console errors, R75 module od 15 / queue 6 / added 6 / chunks 2 / err null; real keys: prompt "Press E: Open the door of NEON THREADS", E opened the door, W walked in to [192.65, 0, 155.9] (insideShop "clothes"), S walked back out to [193.46, 0, 155.89] (insideShop null), pause menu reads v3.54.0 (`shots/r75/launch.json`, `shots/r75/launch_menu.png`, `launch_ingame.png`, `launch_walk_in.png`, `launch_walk_out.png`, `launch_pause.png`).
- GitHub: evidence on main (commits 2e10be59, 7a17cd0f, a7a6d304 and this delivery note); release https://github.com/Umbrit/vice-harbor/releases/tag/v3.54.0.
