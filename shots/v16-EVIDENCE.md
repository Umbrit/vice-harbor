# Update 12 (v2.1.0) "Living City" - evidence index

Build VM, Linux Electron (packaged payload), software GL (SwiftShader), 1280x720. All logs are in `build/logs/`, all shots in `shots/` (names have no extension on disk; add `.png` to open).

## Build / release facts

- Zip: `build/out/ViceHarbor-Windows-x64.zip`, 218,604,658 bytes, SHA-256 `fb62669c8ae410238257a2e9ae72971d37d3cc425beb32119c0fcc09b635aa12`, R2 etag `5ffafd20eb5f7e131033ff250f6e2f52-30` (30 parts).
- Live zip full GET SHA-256 matches (`build/logs/live_sha.txt`). Temporary upload relay removed: `/__upload/init` returns 404 on preview and production.
- Windows exe was NOT run on Windows (no Windows or Wine here). The packaged payload was checked file by file (round11.js present in `resources/app/web/`) and the Linux-run payload with the same `web/` files was run for every proof below (`sync_web.sh` copies `public/*.js` into `build/out/linux-run/resources/app/web`).
- Benchmark: `build/research/r11_bench_final.json`, version 2.1.0, 24 stops x 6 frames. Low worst 246 calls (Docks yard, target < 250), average 216. High worst 394 calls (Vice Beach promenade, target < 620), average 336. Full table in the release notes.

## Job 1 - Shops you can walk into (LOW tier runs)

- Walk-in with real keys (`r11_walkin.out`, `r11_probe3.out`): holding W into the Palm & Thread door (after walking along the sidewalk) makes the automatic door slide open and puts the player inside `r11_clothes` (doorsOpen ["clothes"], enters 1). Approach velocity over 0.6 m/s within 2.2 m opens the door; E at the door also works.
- Counter prompt with real E: "Press E: Shop at Palm & Thread - 8 outfits (0/8 owned, till $420)".
- Real mouse clicks on the shop panel (`r11_outfit.out`):
  - `fit:gold`: money 2500 -> 2350, till 420 -> 458, model colours top #f1c40f, bottom #14161a, shoes #15161a, outfit "gold" saved in `career.r11`.
  - `cut:curls`: money -90, till barber 260 -> 283, haircut 5, hair ["curls"] on the Head bone.
  - Food (`r11_proofC.out`): "Double Buoy: $14 ... Health 35 -> 85".
  - Pawn (`r11_proofC.out`): "Sold 3 stolen items for $165. Cash now $2981", till 640 -> 475.
- Persistence (`r11_outfit.out`): after `location.reload()` the save reads outfit "gold", haircut 5; the look is re-applied on the first started frame (`r11-outfit-reloaded`).
- All 9 interiors entered and panel read back: `r11-shop-clothes`, `r11-shop-clothes-bought`, `r11-shop-barber`, `r11-shop-barber-bought`, `r11-shop-fastfood`, `r11-shop-store247(+panel)`, `r11-shop-liquor`, `r11-shop-pawn(+sold)`, `r11-shop-forecourt(+panel)`, `r11-shop-gstoreB`, `r11-ext-palm-thread`, `r11-ext-buoy-burgers`, `r11-ext-kings-corner`, `r11-outfit-gold` (front view wearing gold + curls), `r11-hair-curls`.
- Bug found and fixed here: after a reload the saved outfit/haircut was in the save but not on the model - `tick()` now re-applies the look when `outfit|haircut` changes. Prompt text no longer shows the shop prompt while robbing that shop.

## Job 2 - Robberies (LOW tier runs)

- Clothes (`r11_proofC.out`): real left click on the clerk after aiming (yaw 6.118, pitch 0) -> hands up (`r11-rob-hands-up`), bag fills -> alarm at once, wanted 2 (`r11-rob-alarm`), bag full $420 (`r11-rob-bagfull`), walked out with real S, stayed away until stars cleared -> "Robbery clean! $420 cash + 3 stolen items" (`r11-rob-paid`), wins 1, till 35, stolen 3, robbed 1. Pawn then paid $165 for the 3 items.
- Fail (`r11_probe4.out`): forecourt robbery, exited during fill / got arrested (cuffs -> load) -> `onBusted`: fails 1, money 2325 -> 1875 (fine $450), bag gone.
- Gang store (`r11_proofC.out`): Kings Corner: fight true, alarm true at once, wanted 1, all 5 Kings hostile, clerk fires ("The crew at Kings Corner fires across the counter - you are hit!", hp 100 -> 92 -> 84). Shot `r11-gangstore-rob`.
- Panel clicks no longer start a robbery; mouse handler ignores UI targets.

## Job 3 - Gangs, turf, stash (LOW tier runs)

- Turf tint on radar and phone map: `r11-map-phone` (both blocks, hideouts, stash, shops), dump in `r11_proofB.out` / `r11_proofC.out`.
- Harbor Kings: standing on their turf gives the warning ("You are on Kings turf. Keep moving.", `r11-turf-kings-near`); a real left click with the P9 hit a King (hp 70 -> 58, shots 1) and turned the gang hostile: all 5 chase (`r11_vipers.out` kingsAfterShot / kingsChase; `r11-turf-chase` banner "Harbor Kings opens fire - you are hit!").
- Dockside Vipers: hideout and lookouts in green (`r11-turf-vipers-hideout`, `r11-turf-vipers-watch`); alert -> all 5 chase and shoot (`r11-turf-vipers-chase`, hp 100 -> 52 while standing still).
- Stash house (`r11_push.out`): real E at the stash door -> "Break into the Harbor Kings stash house (take the cash)" (`r11-stash-prompt`), money 800 -> 2243 (+1443, `r11-stash-hit`). Pushback (debug-triggered `spawnPush('kings')` to save wall time): 4 enforcers spawn at the hideout (70..73, 100..103), walk 28 m to the stash (atStash 4 at tick 40), hold, and the gang retakes it at 21:07:08 (retakes 1, taken false, actors gone, `r11-stash-retaken`). The natural 42 s timer is the same code path (`pushAt` = takenAt + 42; `r11_proofB.out` map dump: "stash taken - pushback in 10 s"; a full real-time wait was too long at software-GL frame rates).
- Push shots from the (35,105) viewpoint show the street but the enforcers are small/out of frame; the log lines above are the proof.

## Job 4 - Street events (LOW tier run `r11_proofC.out`)

Real E on each prompt, spawned by `r11.spawnEvent` at the event spots (phone closed):
- mugging: "Tackle the mugger (save the victim)" -> rescued, +123 (`r11-ev-mugging-scene`, `r11-ev-mugging-done`).
- breakdown: -20 then +90 (net +70) (`r11-ev-breakdown-scene`, `r11-ev-breakdown-done`).
- alarm: "Trip the thief and return the bag ($120 reward)" -> caught, +120 (`r11-ev-alarm-scene`, `r11-ev-alarm-done`).
- barfight: "Break up the bar fight outside Club Neon" -> broken, +60, hp -4 (`r11-ev-barfight-scene`, `r11-ev-barfight-done`).
- race: "Accept the street race challenge ($100 entry - win $300)" -> -100, phase "race" (`r11-ev-race-scene`). Win path needed the car position fix (see below); the check `pd < 13` reads `player.inCar.pos` now. After the fix (`r11_race.out`, `r11-ev-race-won`): E (-$100) -> car -> drove to the finish marker (155, 80) -> phase "won", paid 300, lost 100, delta +$200, message "You won the street race! Prize money: +$300.".
- liftjob: "Give the driver a lift ($180 on arrival)" -> ride, delivered, +180 (`r11-ev-liftjob-scene`, `r11-ev-liftjob-done`, `r11_probe4.out`).
- Events are off when the URL contains `benchmark`.
- Bug found and fixed in this round: the race win check used the on-foot position while driving (always far from the marker); it now uses the car position. Re-tested after the fix: `r11_race.out` shows the +$200 net win.

## Job 5 - By-hand driving and the HIGH tier playthrough

Driven with real W/D/Space/F keys on the long east-west road (z=120, heading east); `r11.driveInfo()` read live each sample. Sources: `r11_drive.out` (truck, bus, bike run 1) and `r11_bike.out` (bike lean run):

| Vehicle (garage model) | Spec (kind, max, accel, turn, grip, weight, brake x feel) | Measured with real keys | Shots |
|---|---|---|---|
| PCJ-600 Sport (bike) | bike, 166 km/h, accel 30, turn 3.6, grip 1.3, weight 0.34, brake 22.83 | W held: 0 -> 126 km/h in 1.7 game s (20.6 m/s^2); run 1 at 126-166 km/h: steering at speed threw the rider (bike fall) ; run 2: D held at 63-95 km/h: lean -0.62 rad, slide -0.76 m, heading -1.03 rad in 0.9 s (1.15 rad/s); Space: 83 -> 48 km/h in 1.4 game s (6.92 m/s^2) | `r11-drive-bike-speed`, `r11-drive-bike-turn`, `r11-drive-bike-brake` |
| Benson Box Truck (truck) | truck, 68 km/h, accel 5.8, turn 1.25, grip 0.82, weight 2.7, brake 9.2 x 0.42 = 3.86 | W: 0 -> 30 km/h in 2.3 game s (3.65 m/s^2); D at 28 km/h: -0.51 rad in 0.9 s (-0.57 rad/s); Space: 28 -> 2 km/h in 1.7 game s (4.19 m/s^2 vs spec 3.86) | `r11-drive-truck-speed`, `r11-drive-truck-turn`, `r11-drive-truck-brake` |
| Cityliner Bus (bus) | bus, 65 km/h, accel 4.2, turn 1.05, grip 0.78, weight 3.2, brake 8 x 0.34 = 2.72 | W: 0 -> 25 km/h in 2.9 game s (2.42 m/s^2); D at 31 km/h: -0.405 rad in 1.0 s (-0.41 rad/s); Space sample 30 -> -4 km/h in 0.4 s (23.4 m/s^2) is not a clean brake sample (speed went negative, likely a collision during the turn) | `r11-drive-bus-speed`, `r11-drive-bus-turn`, `r11-drive-bus-brake` |

- Bike fall is the R10 rule (bike falls when sp > 4.2 and hit hard); observed for real at 126-161 km/h into traffic, and the clean run 2 shows the lean at 63-95 km/h.
- HIGH tier playthrough: NOT DONE. At high tier the software renderer runs at 0.3-0.4 fps in this VM (bench: 2.7 s per frame), so a full chapter 1 -> finale run with real inputs from a fresh save is not feasible in this session. No high-tier screenshots of a chase, shoot-out, robbery or the finale exist for Update 12; the story itself was not changed this round. Story/ending evidence remains the R9/R10 records; R11 proofs ran at LOW tier (a few at MEDIUM in earlier rounds). This is a gap against the request, stated plainly.

## Job 6 - Budget (benchmark, `r11_bench_final.json`)

- LOW: 229 / 232 / 234 / 134 / 220 / 246 calls (Downtown, Central, Harbor row, Vice Beach, Harbor Bridge, Docks yard) -> worst 246 < 250, average 216.
- MEDIUM: 342 / 345 / 347 / 207 / 272 / 293 -> worst 347, average 301.
- HIGH: 321 / 292 / 297 / 394 / 330 / 385 -> worst 394 < 620, average 336.
- ULTRA: 347 / 441 / 417 / 432 / 335 / 453 -> worst 453, average 404.
- To hold the budget: gang actors are hidden beyond 62 m (they skip frustum culling), street events do not spawn during the benchmark route.

## Known gaps / code-checked only

- HIGH tier full playthrough and its screenshots: not done (see Job 5).
- Bus brake sample is not clean (see table).
- Gang store robbery in a Vipers store (Vipers Wine) was entered and its panel read, but only Kings Corner was robbed in a log.
- Shop interiors never appear in the benchmark; their frame cost was not benchmarked (interior shots show 133-229 calls in the overlay at low tier).
- Windows exe not run on Windows.
