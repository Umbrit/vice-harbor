# Round 81 (Update 81) — v3.60.0 evidence: the city alive

Short repository copy: headline tables, ship checks and honest notes. The full 21 KB evidence file (`shots/r81/EVIDENCE.md` in the delivered round, with every log line and shot quoted) is the reference.

Base: v3.59.0 (Update 80). Date: 2026-12-28. New module `public/life81.js` (`createLife81`, `CAPS81`, `SHOP_TALK81`); hooks in `public/game.js` (`R81ref`, `__game.r81`, `__game.r81State()`, `__game.r81Sim(dt, n)`, `APP_VERSION = '3.60.0'`), `public/realism.js` (posed bust variants), `public/round21crowd.js`, `public/round21.js`, `public/round18.js`; download page text in `public/download/index.html`. `ref_b` files untouched.

## 1. People in every car — real-key walk-past (Medium quality, where cars draw to 64 m)

Script `sc_r81_walk_med.cjs`: the player walks along the west pavement of Ocean Drive from z = 70 toward the parked R18 sedan at (197.65, 110) with the **real W key**; at five stops W is released, `__game.r81.driverAt(197.65, 110)` and `nearestDriver()` are logged and a shot is taken.

| Shot | Log line | Player -> car | Gap | Car drawn (group visible) | Driver visible | Passenger |
|---|---|---|---|---|---|---|
| driver_med_41m.png | walk40 | (196.15, 70.00) -> (197.65, 110.00) | **40.03 m** | False | True | None |
| driver_med_30m.png | walk30 | (196.05, 82.14) -> (197.65, 110.00) | **27.91 m** | True | **True** | None |
| driver_med_20m.png | walk20 | (196.05, 92.19) -> (197.65, 110.00) | **17.88 m** | True | **True** | None |
| driver_med_10m.png | walk10 | (196.05, 102.23) -> (197.65, 110.00) | **7.93 m** | True | **True** | None |
| driver_med_3m.png | walk3 | (196.05, 108.08) -> (197.65, 110.00) | **2.50 m** | True | **True** | None |

- Read the table by the car-draw LOD: the Medium tier draws the nearest parked cars first (8 parked cars within 64 m). At 40.0 m the target car is **not drawn at all** (whole car group culled) — there is no driverless car on screen. From 27.9 m down to 2.5 m the **same car** is drawn and `driverVisible` is true at every stop: no swap, no vanish, no driver pop apart from the car.
- Driver census: Washington Ave scanned 1209 cars, in view 7, drivers 7, passengers 3; Ocean Drive scanned 2416, in view 14, drivers 14, passengers 8; `noSeat []`. 71 driver busts + 40 passenger busts added on top of the R80 set; 42% passenger share by hash; one mesh per bust, one shared material.
- The Low tier draws cars only to 26 m (run `r81_walk.out`: a car 34 m from the camera is culled entirely); the walk-past proof is therefore at Medium.

## 2. Traffic — 60 s census (`__game.r81Sim(0.05, 1200)`, Low, 13:12, clear, total run 2 min)

| Site | Lane changes | Turns | Overlap events | Overlaps at the stop | Mounted on pavement | Pedestrian hits | Longest wait at a red |
|---|---|---|---|---|---|---|---|
| Washington Ave (166.3, 30.5, Ocean Drive junction) | **147** | **85** | **35** | 3 | 0 | **0** | 25 s |
| Ocean Drive (beach foot, 202.0, 47) | **107** | **63** | **58** | 2 | 0 | **0** | 30 s |

- First overlaps, Washington Ave: t=13.7 sedan(164.6,157.5,x-1) vs sedan(164.2,157.5,x-1); t=17.5 sports(115.3,122.5,x1) vs truck(111.9,122.5,x1); t=17.8 sports(116,122.1,x1) vs sedan(115.1,122.5,x1); t=17.8 truck(111.9,122.5,x1) vs sedan(115.1,122.5,x1).
- First overlaps, Ocean Drive: t=0.2 sedan(-35.3,-37.5,z-1) vs sedan(-39.1,-37.2,z-1); t=0.2 sedan(200.3,8.6,x1) vs sports(200.3,11.8,x1); t=0.2 sports(205.1,107.9,x1) vs sports(205.1,109.8,x1); t=2.8 sedan(200.3,8.6,x1) vs sports(200.3,11.8,x1).
- **Honest: overlaps between cars are not zero.** Iterations: the first R81 build had 140 overlap events and 51 pedestrian hits in 60 s; after the junction-claim sweep fix 25; after the box-empty radius 6.5 m, the turning-car exclusion and the length-based `stopD` 16 (junction cut run). The final build reads **35** at Washington Ave and **58** on Ocean Drive, with **0 pedestrian hits** at both sites, 0 pavement mounts, 0 waits past 30 s at a red. The remaining events are short car-to-car box overlaps: turning cars in the junction box, and the R21 queue platoons at the Ocean Drive zebra crossings when a platoon restarts. Not a car through a crowd.
- Rules: junction claims (one axis at a time; a turning car keeps the claim until the turn ends), box-empty check before a turn, give way to a signalling car ahead, queue at red + pull away, yield to people on the road/zebra, R7 overtaking cancelled within 17 m of a junction or on a red, car-following stop clamp with length-based gap, stop line moved 4.6 -> 5.9 m, turns start at 5.05 m. Ocean Drive moving cars and the R21 queue platoons follow the same rules.
- Junction shots `junction_eye_{0s,60s}.png`, `junction_top_{0s,60s}.png` come from an earlier build of this round (`r81_shots.out`: 62.6 s, 156 lane changes, 89 turns, 16 overlap events, 154 crosser-step hits). The crosser hits are what the final per-tick `crowdHold` rule fixed.

## 3. Pedestrians — 60 s census

| Site | Walkers now | Grid walkers | Crossers completed | Pairs | Threes | Talkers | Sitters | Joggers now | Bodies inside geometry now / max | Geometry hit list |
|---|---|---|---|---|---|---|---|---|---|---|
| Washington Ave | 1 | 41 | 0 | 5 | 3 | 19 | 3 | 1 | 0 / 0 | [] |
| Ocean Drive | 1 | 0 | 2 | 5 | 3 | 19 | 2 | 1 | 0 / 1 | [] |

- `geomHits` (talkers, shop customers, shop staff, R21 movers, sitters, joggers) returned `[]` at both sites. The heartbeat saw 0 bodies inside geometry at Washington; at Ocean Drive the maximum was 1: one jogger sample at (209.7, 117.14) inside the box of a moving `truck` (a moving-vehicle box test, not a static solid).
- Rules: grid pedestrians cross only on their walk light and wait at the kerb; R21 zebra crossers wait at the kerb until the queue platoon is not pulling away, is not rolling (v > 0.25 m/s) and is more than 1.5 s from its next pull-away phase; platoons hold the moment a crosser is between the kerbs. 8 talk groups (5 pairs + 3 threes = 19 people) with speaker cycles (2.6 s slots) that pose Head / Neck / Spine / upper + lower arms; joggers, sitters, the bus queue; R21 waiters and the photographer moved out of bench/palm; two R18 parked cars in the roadworks zone removed. Shots `talkers_pair.png`, `talkers_three.png`, `peds_busstop.png`, `peds_cafe.png`.
- **The cast models have no jaw bone**, so the mouth does not move; the head, neck, spine and arms do.

## 4. Shops and cafes with life — real keys

Real **E** opens the door, real **W** walks in (until `insideShop`), to the counter, and back out through the door. Wallet: $600 start; clothes -$35, cafe -$15, barber -$25, pawn -$120 -> $455.

| Shop | Door (real E) | Walked in (real W) | Buy (real E at the counter) | Walked out (real W) |
|---|---|---|---|---|
| **NEON THREADS** | door open 1 | True at (192.13, 155.9) -> greets 1, talking 4 s, 2 customers | "Buy the Yellow tee — $35" -> $600 -> **$565** | True at (193.92, 152.8) |
| **SUNSET CAFE** | door open 1 | True at (191.84, 163.82) -> greets 1, talking 4 s, 2 customers | "Buy burger & fries — $15 (+40 health)" -> $565 -> **$550** | True at (193.91, 166.8) |
| **CLIPPER & CO** | door open 1 | True at (192.13, 171.5) -> greets 1, talking 4 s, 1 customer | "Get a haircut — $25" -> $600 -> **$575** | **False** at (191.15, 174.6), inside still True |
| **BAY ELECTRONICS & PAWN** | door open 1 | True at (192.25, 179.42) -> greets 1, talking 4 s, 1 customer | "Buy body armour — $120 (armour 100)" -> $575 -> **$455** | True at (193.92, 176.2) |

- **One gap**: the scripted walker could not get back to the door inside CLIPPER & CO (small room, barber chairs and the south wall corner). For CLIPPER & CO the door, entry, clerk, counter prompt and buy are proven by keys; the walk-out is not. Walk-outs are proven by keys in the other three.
- Shots `shop_<id>_{0_approach,1_counter,2_outside}.png`. On room entry the clerk looks up, turns to the player, gets a speech bubble and the on-screen line (`SHOP_TALK81`).

## 5. Rain at the play camera (day and night)

`__game.setWeather('rain', true)`: day 13:12 at (202.0, 47) and night 21:31: rain `{"raining": true, "umbrellas": 5, "wipers": 6, "fastWalkers": 5}` at both times. Shots **`rain_day.png`**, `rain_day_street.png`, **`rain_night.png`**, `rain_night_street.png`. R81 adds instanced umbrellas (28, 1 draw call), instanced wiper blades (24, 1 draw call, cars within 34 m), traffic tyre spray (fx pool, 3 per frame) and faster walkers in rain (x1.34, joggers x1.06); streaks, wet road, reflections, puddles and DOM wipers are the game's own rain.

## 6. Cost (play camera, 1280x720, 1 sample, SwiftShader on the Linux VM)

Before = v3.59.0 web tree, after = v3.60.0 `public/`, same script in the same session (`sc_r81_perf.cjs` = R80 script + rAF frame ms). Washington Ave measured during the R80 delivery job. Table also in `shots/r81/numbers_table.md`.

| Tier | View | Time | Calls before -> after | % | Tris before -> after | % | Frame ms before -> after (SwiftShader) |
|---|---|---|---|---|---|---|---|
| High | beach foot | day | 705 -> 728 | +3.3% | 1,276,022 -> 1,303,159 | +2.1% | 3683 -> 4950 |
| High | beach foot | night | 716 -> 745 | +4.1% | 1,256,839 -> 1,282,816 | +2.1% | 4100 -> 3817 |
| High | Washington Ave | day | 621 -> 619 | -0.3% | 941,880 -> 926,075 | -1.7% | 3850 -> 5616 |
| High | Washington Ave | night | 625 -> 625 | +0.0% | 876,044 -> 837,578 | -4.4% | 3083 -> 3667 |
| Low | beach foot | day | 388 -> 411 | +5.9% | 623,980 -> 635,847 | +1.9% | 1667 -> 1633 |
| Low | beach foot | night | 401 -> 426 | +6.2% | 603,011 -> 615,316 | +2.0% | 2333 -> 1567 |
| Low | Washington Ave | day | 505 -> 507 | +0.4% | 750,434 -> 752,769 | +0.3% | 2283 -> 1650 |
| Low | Washington Ave | night | 508 -> 503 | -1.0% | 646,332 -> 630,700 | -2.4% | 1617 -> 1600 |

- Draw calls and triangles are within +6.2% / -4.4% in all 8 views (target ±10%). **Frame-ms caveat**: on SwiftShader the median of 5 frames moves by 28–46% between runs at the same draw-call count, so the ±10% check is on draw calls and triangles and the frame-ms column is for information only.
- `CAPS81` = {"talkGroups": 6, "talkers": 15, "shopCustomers": 6, "umbrellas": 28, "wiperBlades": 24, "sprayPerFrame": 3}; its `talkGroups` / `talkers` fields are stale comment-like values — the real build makes **8 talk groups / 19 talkers** (section 3). Low "after" was measured before the final per-tick `crowdHold` change (simulation only, no draw effect; not re-measured to keep the shipped zip = measured tree).

## 7. Ship checks (v3.60.0)

- **Zip**: `ViceHarbor-Windows-x64.zip` **223,392,654 bytes (213.0 MiB)**, sha256 `47fde7f0beb66127ded129fc151d8459d9c8845c04672f834181f5214f60afed`.
- **Download page** https://vice-harbor-75dm0r.freebuff.site/download/ : "Update 81 · v3.60.0", "223,392,654 bytes (213.0 MiB)"; served `/life81.js` 200 (57772 bytes, sha matches); served `/game.js` `APP_VERSION = '3.60.0'`; upload relay removed (`/__upload/init` -> 404).
- **Served = built**: the zip downloaded from the site hashes to `47fde7f0beb66127...` = the built zip: **True**.
- **Fresh unzip**: byte-identical to `public/`: index.html, game.js, life81.js, jobs80.js, drive79.js, round21crowd.js, round21.js, round18.js, ui.js, realism.js, download/index.html.
- **Fresh unzip launch check (Low, rc=0, console=95, errors=0, exceptions=0, logErrors=0, loadingFailed=0)**: boot `ver 3.60.0, tier low, r81 True`, drivers in view 2 (drv 2, pax 0, noSeat []), shops clothes/cafe/barber/pawn (2/2/1/1), talkers 19; real P phone open, DOM click GIGS -> rows 9, faces 8, start buttons 8; phone closed clean; real W on foot moved 4.59 m; near driver `driverVisible true`; console errors [].
- **Real-key runs**: walk-past (real W), shops (real E / W), launch (real P / DOM / W). **Debug API only**: the 60 s censuses and fast-forward (`__game.r81Sim`), junction shots (teleports + fixed camera), `driverAt` distances, the rain weather switch, the shop walk-in targets for the shots (the walking itself is real W).

## What Amrit must do on Windows

The Windows `.exe` cannot run on this Linux VM; the fresh unzip was booted from the zip's web tree on Linux (the same `resources/app/web` files, byte-identical to `public/`). On Windows: download the zip from the page, check its SHA-256, unzip, run `ViceHarbor.exe`, start at **High** quality, and check: cars show a driver (and often a passenger) from far away; walk up to a parked car on Ocean Drive and the driver stays; watch the Washington Ave junction for a minute; walk Ocean Drive for talkers, sitters, the bus queue and joggers; press E at NEON THREADS, SUNSET CAFE, CLIPPER & CO and BAY ELECTRONICS and walk in (clerk speaks, customers inside, buy with E, walk out); set weather to rain and look at the road at night.
