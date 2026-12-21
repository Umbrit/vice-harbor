# Update 17 (v2.6.0) — a city that thinks: evidence and proofs

**Build:** `ViceHarbor-Windows-x64.zip` — 219,393,148 bytes (209.2 MiB), SHA-256 `4a40654dea4ad3da056c684689cd8e79dca60a78ff2316a867d6923ced6d0c3f`
**Download page:** https://vice-harbor-75dm0r.freebuff.site/download/ (the zip is not attached to the release; the release links the page)
**Live check:** the zip from the page is 219,393,148 bytes with the same SHA-256; `/round16.js` on the site has the SHA-256 of `public/round16.js` (`ef6dea2c9fa383c3e5070f06b748d0d6fca622cbacf9edc3d22529dc1c3baeae`). Same on the preview site.
**Tests:** Linux build VM, Electron 45.8.2, **no GPU** (SwiftShader). All evidence runs used the Low tier (HUD on the shots: 1.2–2.8 fps). Every number was printed by this build (`build/logs/r16_ev_*.out`); every scenario ended with `errs []`.
**Not proven here:** Windows, a real GPU, 60 fps on hardware, High tier (not run this round), a physical controller, sound by ear (§8).

Each scenario (`build/research/sc_r16_ev_*.cjs`) runs the packaged app (`build/out/linux-run`, the same `resources/app/web` payload as in the zip), uses real frames for screenshots, and reads the log ring `[r16] <tag> <json>`. Debug helpers place cars, people or officers at a known spot (`stageRoad`, `stallAt`, `stageLine`, `copAt`…); the reaction measured is the shipped game code.

---

## 1. Traffic reacts (`r16_ev_traffic1.out`, `r16_ev_argue.out`)

**Proof 1 — Siren pull-over.** Patrol at (0, 22), siren on, 10 city cars in range (`stageRoad(0, 10)`; `trafficTick` pulls them over):

```
[r16] siren {"event":"siren on","unit":"patrol","at":[0,22],"stars":0}
[r16] siren {"result":"path cleared","carsMoved":10,"carsAtKerb":10,"meanLateralM":2.67,"minLateralM":2.67,"maxLateralM":2.67,"meanStoppedS":15.5,"maxStoppedS":15.87,"unitAt":[0,22]}
```

10 moved, 10 at the kerb, all **2.67 m** sideways (lane centre to kerb lane), stopped a mean of **15.5 s** (max 15.87 s). Shot `r16_ev_siren_pull.png`.

**Proof 2 — Stalled car jam and route around.** Car stalled at (2.5, 26) for 60 s in the north-bound lane of road x = 0:

```
[r16] jam-start {"stalledCarAt":[2.5,26],"axis":"z","dir":1,"stallS":60}
[r16] jam-around {"carAt":[2.5,20.4],"blockerAt":[2.5,26],"gapM":5.6,"laneClearAheadM":40,"waitedS":12.3}
[r16] jam {"blockedAt":[2.5,26],"blocker":"stalled","queueMax":3,"waitedCars":2,"waitMeanS":8.08,"waitMaxS":12.33,"waitListS":[12.33,3.83],"rerouted":1}
```

Queue **3**; **2** cars waited (12.33 s, 3.83 s; mean **8.08 s**, max **12.33 s**); **1** went around (5.6 m gap, 40 m clear, waited 12.3 s). `jamStep0..5`: cars at z 20.4, 15.4, 10.4 hold behind the stalled car (speed 0, `q:true`); a later car passes at x −1.1…−4.8 (oncoming lane) at 6 m/s. Shots `r16_ev_jam_queue.png`, `r16_ev_jam_pass.png`, `r16_ev_jam_clear.png`. Only a stalled queue leader opens an episode (not red lights); waits under 0.5 s do not count. An earlier run: `queueMax 5, waitedCars 4, rerouted 3`.

**Proof 3 — Low-speed crash: driver out, argue, back, drive off.** Player car (2.5, 62) hits a traffic car (2.5, 66):

```
[r16] argue {"phase":"low-speed crash","speedAtHit":6.73,"kmh":24,"trafficCarAt":[2.5,66],"playerCarAt":[2.5,62.7],"driverPed":7,"stars":0}
[r16] argue {"phase":"driver out","at":[4,66.2],"walkTo":[4,62.9],"walkM":3.28}
[r16] argue {"phase":"at the driver window","walkedM":3.28,"walkedS":1.2}
[r16] argue {"phase":"argue","line":1,"who":"driver","text":"Are you blind?! You hit my car!"}
[r16] argue {"phase":"argue","line":2,"who":"player","text":"You stopped right in front of me!"}
[r16] argue {"phase":"argue","line":3,"who":"driver","text":"Learn to drive! I'm calling it in!"}
[r16] argue {"phase":"driver walks back","walkM":3.28}
[r16] argue {"phase":"driver in car","totalS":5.7}
[r16] argue {"phase":"car drives off","speed":12.9,"kmh":46,"movedM":13.33}
```

**24 km/h** (6.73 m/s), 0 stars; walk **3.28 m** to the window; argument ends after **5.7 s**; drives off at **46 km/h**, moves 13.33 m. The argument starts when the player's car (car, van, truck) hits a traffic car at 4.2–12 m/s (15–43 km/h) within 3.9 m (`trafficTick`); only the 24 km/h case was run. Filmstrip (8 frames): `r16_ev_argue_1_out.png`, `_2_walk.png`, `_3_line1.png`, `_4_line2.png`, `_5_line3.png` (bubbles), `_6_back.png`, `_7_back_in.png`, `_8_driveoff.png`.

---

## 2. Pedestrians remember (`r16_ev_peds.out`)

**Proof 4 — Recognition over 30 s at 3 stars.** 20 people in two lines in view (`stageLine` twice), wanted 3, 30 s window:

```
recResult {"eligible":43,"recognised":19,"byAction":{"point":10,"shout":10,"phone":9},"windowS":30.2,"ratePer30":0.44}
```

**43** could see the player; **19** recognised him in 30.2 s → **0.44 per 30 s** per person in view (point 10, shout 10, phone 9). Log: `[r16] recognise {"action":"point","pedAt":[4.8,16.5],"effect":"points at the player and shouts","wanted":3}`; phone: "phoned the police: last-seen position updated, dispatch alerted, wanted timer reset". Shot `r16_ev_recognise.png` ("Yes, officer — he's here!", "Stop! It's the suspect!"). First full run: `eligible 40, recognised 23, ratePer30 0.57`.

**Proof 5 — Reactions.**

```
[r16] react-gun {"at":[8.4,27],"seen":39,"flee":11,"film":16,"toward":36}
[r16] react-body {"bodyAt":[8.4,20.3],"seen":33,"flee":15,"gather":11,"film":7}
[r16] react-pavement {"carAt":[8.4,34.5],"kerbOffsetM":5.5,"seen":31,"flee":7,"gather":10,"film":14}
```

- Gun drawn: 39 saw, 11 ran, 16 filmed, rest did not stop (`r16_ev_react_gun.png`, "Whoa — he has a gun!").
- Body on the pavement (`killAt(8.4, 20.3)`, `respawn` 8 s): 33 saw, 15 ran, 11 gathered in a ring, 7 filmed (`r16_ev_react_body.png`).
- Car on the pavement (5.5 m from lane centre): 31 saw, 7 ran, 10 gathered, 14 filmed (`r16_ev_react_pavement.png`, "Get off the pavement!").

**Proof 6 — Day and night crowd (`censusAt`).**

| | Day 11:00 | Night 23:00 |
|---|---|---|
| On the street | **43** (workers 12, casual 14, elders 4, swimmers 4, tourists 5, gang 1, joggers 3) | **19** (casual 14, elders 4, gang 1) |
| Gone home | 0 | **25** (workers, swimmers, tourists, joggers) |
| Coats / pairs | 0 / 0 | **10 / 4** |
| Traffic awake (moving / stopped) | 40 (10 / 30) | 20 (7 / 13); **20 parked** |
| Shops open | 11 of 12 | 6 of 12 (incl. Club Neon) |
| Street events | 2 (crate, wallet) | 1 (dice game) |

`r16_ev_night_crowd.png` (coats, pairs); day street `r16_ev_tod_midday.png`.

---

## 3. Police escalate (`r16_ev_police.out`)

**Proof 7 — On foot: chase → radio → shout → cuff.** Wanted 1, officer placed at (8.4, 15.5), shipped AI (`escalateLogs`):

```
[r16] chase {"phase":"officer chasing on foot","officerAt":[8.4,16.1],"playerAt":[8.4,20],"dist":3.9,"stars":1}
[r16] radio {"from":"Officer on foot","to":"Dispatch","say":"Suspect on foot at (8, 20). Request backup.","officerAt":[8.4,16.1],"dist":3.9,"unitsActive":1,"backupDelayS":0.4}
[r16] shout {"text":"Freeze! VHPD!","officerAt":[8.4,16.1],"dist":3.9}
[r16] cuff-attempt {"phase":"officer reaches for the cuffs","officerAt":[8.4,17.7],"dist":2.3,"reachS":0.8}
[r16] cuff {"phase":"cuffs on — arrest sequence started","at":[8.4,20],"officerAt":[8.4,18.3],"afterS":0.8}
```

Cuff reach **0.8 s** at 2.3 m, then the base arrest starts (`state().arrest` true at S.time 2.2). Bubbles: "Dispatch, suspect on foot at (8, 20). Send backup!", "Freeze! VHPD!", "You're under arrest!". Shots `r16_ev_police_shout.png`, `r16_ev_police_cuff.png` (1 star). Bug fixed: base arrest timer (0.95 s at 2.5 m) finished before the R16 cuff; base `updateFootCops` now skips its arrest build-up while `R16.handlesCuff(f)` is true.

**Proof 8 — 4-star cordon.** Wanted 4, player at (8.4, 60); `cordonNow()` (in play `buildCordon()` runs on its own at 4 stars):

```
[r16] cordon {"stars":4,"road":"z-road x=0","at":[0,100],"playerAt":[8.4,60],"cruisers":[{"x":-2.6,"z":100,"heading":-1.57},{"x":2.6,"z":100,"heading":-1.57}],"cones":8,"officers":4,"officerAt":[[-3.6,98.4],[-1.2,98.4],[1.2,98.4],[3.6,98.4]],"blocks":"two cruisers across both lanes + 8 cones + 4 officers in a line"}
```

Cordon at **(0, 100)** on z-road x = 0: cruisers (−2.6, 100), (2.6, 100); **8 cones** at z 96.8 (x −4.5…4.5); **4 officers** at z 98.4 (x −3.6, −1.2, 1.2, 3.6). Shot `r16_ev_cordon.png` (4 stars, "SEARCH AREA 78 m").

**Proof 9 — 5-star Air One at night.** 22:30, wanted 5, player at (16, 36):

```
[r16] radio {"from":"Air One","to":"all units","stars":5,"say":"Air One airborne over (16, 36). Searchlight on the suspect. Ground units close in.","heliAt":[34.5,27,60.1],"playerAt":[16,36]}
air2 {"air":{"called":true,"calls":1,"pin":{"x":22,"y":22,"z":40},"heli":[22,22,40],"coneVisible":true,"poolVisible":true}}
```

Air One calls on the radio; searchlight cone and light pool visible (helicopter held at (22, 22, 40) with `airPin` for a steady photo). Shot `r16_ev_air_night.png`: "AIR ONE · 5 STARS · SEARCHLIGHT ON SUSPECT — 16, 36".

**Proof 10 — Escape timer.** Wanted 1, last seen (8.4, 20), one patrol kept at (148, 20) (`keepUnit`), player at (8.4, 92): 72 m away, outside the 48 m circle, unseen:

```
[r16] escape-timer {"s":5.04,"stars":1,"dist":72,"radius":48,"note":"out of the search circle: timer counting"}
[r16] escape-timer {"s":4.72,…} … {"s":0.08,"stars":1,"dist":72,"radius":48}
[r16] escape {"result":"wanted level cleared after leaving the search circle","cleared":true,"starsBefore":1,"timedOutS":1.5,"totalS":0,"radius":38}
escapeMid {"t":6.95,"wanted":1,"timer":4.4,"hiddenFor":0.5,…}
escapeEnd {"t":8.25,"wanted":0,"timer":0,"hiddenFor":1.8,…}
```

HUD timer counted 5.04 s → 0 (base timer 6 s, drained 3.2 × 1.5 = 4.8/s after 1.5 s hidden), 1.5 s from "out of circle" to cleared, wanted 1 → 0. Shots `r16_ev_escape_timer.png` ("ESCAPE 3.4 s · OUT OF SEARCH CIRCLE · 72 m from last seen · circle 48 m"), `r16_ev_escape_cleared.png` ("WANTED CLEARED", 0 stars). Note: `cleared` stays in state after a clear, so `escapeMid` also shows the earlier record from the 5-star test (`starsBefore 5`); this test's record is `starsBefore 1, timedOutS 1.5`. `radius 38` is `searchRadius()` read after wanted dropped to 0; during the countdown the circle was 48 m.

---

## 4. Stealth (`r16_ev_stealth.out`)

**Proof 11 — Detection meter at 8 m: seen, in shadow, behind cover.** One officer 8 m away (`copAt` from `copSpot(8.4, 20, 8)` = (16.4, 20)); wanted 1 so he stays. Series (`t:meter/seen`):

- **Seen, open street:** `0.80:0.1/0  1.07:0.367/0  1.33:0.633/0  1.60:0.9/0  1.87:1/1 …` → meter **0 → 1 in 1.07 s**, then `seen:true`. `seenState {"kind":"officer","meter":1,"d":7.45,"los":true,"sh":false,"cr":false,"rate":1}`. Log `[r16] detect {"result":"SPOTTED","meter":1,"by":"officer",…}` when he closed in. Shot `r16_ev_stealth_seen.png`: HUD "SPOTTED · BREAK LINE OF SIGHT", bar full, 1 star.
- **Crouched in a park shadow:** `shadowSpot {"x":10.9,"z":26,"r":6.5}`, officer (18.3, 29.1), crouch on. Series `4.60:0/0 … 7.53:0/0` — **12 samples over 3 s, meter 0, seen false**. `shadowState {"meter":0,"d":7.47,"los":true,"sh":true,"cr":true,"rate":0}`. Shot `r16_ev_stealth_shadow.png`: bar empty, "HIDDEN IN THE RED ZONE · WAIT IT OUT", officer 8 m away.
- **Crouched behind cover (line of sight blocked):** `coverSpot {"px":-127.6,"pz":-106,"copX":-131.6,"copZ":-112.9}` (7.4 m). Series `8.80:0/0 … 11.73:0/0` — **12 samples over 3 s, meter 0, seen false**. `coverState {"meter":0,"d":7.43,"los":false,"cr":true,"rate":0}`. Shot `r16_ev_stealth_cover.png`: bar empty.

**Proof 12 — Silenced shot: noise radius 5 m, witness vs nobody.** Weapon `silenced` (Whisper .22 Silenced, noise radius **5 m**), real `shoot()`:

- **Witness in earshot** (one person behind the player at 3.6 m):

```
[r16] silenced {"shotAt":[8.4,26],"noiseRadiusM":5,"witnesses":6,"witnessAt":[7.5,24.6],"witnessDistM":1.66,"callAfterS":2.2,"result":"witness in earshot: will phone it in"}
… 2.2 s later …
[r16] silenced {"result":"witness phoned it in: pursuit started","callS":2.2,"wantedBefore":0,"wantedAfter":1,"shotAt":[8.4,26]}
```

`silWitness0 {"wanted":0,…}`, `silWitness1 {"wanted":1,"timer":6,…}`: stars **0 → 1 after 2.2 s**. Shot `r16_ev_silenced_witness.png` (HUD "Whisper .22 Silenced", 0 stars, bubbles "Was that a gunshot? I am calling the police!" and "Whoa — he has a gun!").
- **Nobody in earshot** (27 people within 14 m moved out with `clearNear(14)` in the same step as the shot; then 3 s pass):

```
[r16] silenced {"shotAt":[8.4,26],"noiseRadiusM":5,"witnesses":0,"result":"no one in earshot: no call, no pursuit","wanted":0}
```

`silAlone0 {"clearedFromEarshot":27,"wanted":0,…}`, `silAlone1 {"wanted":0,"timer":6,…,"cops":0}`: stars stay **0**, no call, no pursuit. Shot `r16_ev_silenced_alone.png`. Bug fixed: base `shoot()` reported any missed shot at once when a person stood within the noise radius; silenced shots (`nzR <= 6`) now skip that and `onWitness` handles them.

---

## 5. Time of day (`r16_ev_tod.out`)

**Proof 13.** Per period: `hourRefresh(h)`, 2 s of city simulation, one R11 street event (`r11Spawn('mugging')`), then `censusAt(h)`. Player at (8.4, 30) for all four. Shots, same camera: `r16_ev_tod_morning_rush.png` (08:01), `r16_ev_tod_midday.png` (12:31), `r16_ev_tod_evening.png` (18:31), `r16_ev_tod_late_night.png` (01:31).

| | Morning 08:00 | Midday 12:30 | Evening 18:30 | Late night 01:30 |
|---|---|---|---|---|
| On the street | 44 | 44 | 44 | **20** (24 gone home; 11 coats, 6 pairs) |
| Traffic awake (moving / stopped) | 40 (28 / 12) | 40 (19 / 21) | 40 (12 / 28) | **10** (1 / 9); **30 parked**; 20 asleep from 22:00 |
| Shops open of 12 | **4** | **11** | **8** | **5** |
| Street events active | **2** (mugging + crate) | **3** (mugging + crate + wallet) | **1** (mugging) | **2** (mugging + dice game) |

- Open shops 08:00: Quick-Stop 24/7, Harbor Spirits, Buoy Burgers, Tidewater Fuel. 12:30: all but Club Neon. 18:30: Palm & Thread, Quick-Stop 24/7, Harbor Spirits, Buoy Burgers, Tidewater Fuel, Kings Corner, Vipers Wine, Threads. 01:30: Quick-Stop 24/7, Tidewater Fuel, Kings Corner, Vipers Wine, **Club Neon**.
- Shop hours: `r11_clothes` 09–20, `r11_barber` 09–18, `r11_store247` 24 h, `r11_liquor` 08–23, `r11_fastfood` 24 h, `r11_pawn` 09–18, `r11_forecourt` 24 h, `r11_gstoreA/B` 10–26, `clothes` 09–20, `gunshop` 10–18, `club` 20–04.
- R11 event spots: morning [−32.5, 61], midday [7.5, −4], evening [−7.5, 82], late night [32.5, 19]. Low tier caps visible traffic (1–3 cars on screen in the pictures); the counts are the whole city fleet (40 cars).

---

## 6. New street content: pays money or carries risk (`r16_ev_content.out`)

**Proof 14.** `spots {"dice":[-47,-46.5],"crate":[178.5,58],"pawn":[-7.5,-100],"wallet":[211,14],"ownerAt":[217,13],"workerAt":[171,55.8]}`.

**Dice game (back alley, 19:00–03:00)** — stake $40; win (45 %) pays the $100 pot = **+$60 net**; loss **−$40**. Prompt `E · Roll the dice — $40 stake, $100 pot` (`r16_ev_content_dice.png`). Real **E** key: `diceE {"rolls":1,"wins":0,"last":{"kind":"dice","stake":40,"pot":0,"roll":0.998,"win":false,"net":-40,"money":660,"rolls":1,"wins":0}}` (−$40). Three more rolls with `use()` (same path as E), then a win: `diceAll {"rolls":4,"wins":1,"money":640}` (`diceLogs`: 0.998 loss 660, 0.711 loss 620, 0.844 loss 580, 0.147 **win, pot 100, net 60, money 640**). Not enough cash: `[r16] dice {"refused":true,"reason":"need $40","money":20}` (earlier run).

**Salvage crate (178.5, 58 → Bay Pawn & Loan, 07:00–17:00)** — pays **$150**; risk **1 star** if the dock worker sees you take it. Prompt `E · Take the salvage crate (deliver to Bay Pawn & Loan, pays $150)` (`r16_ev_content_crate.png`). Real **E** key: `[r16] crate {"picked":true,"at":[178.5,58],"workerDistM":6.9,"workerFacing":0.94,"witnessed":true,"stars":1,"pays":150,"deliverTo":"Bay Pawn & Loan (-7.5, -100)"}` → `crateTaken {"carry":true,"wanted":1,"timer":6,…}`. Shot `r16_ev_content_crate_witness.png`: bubble "Oi! Put that back!", 1 star, "The dock worker saw you take it — he is calling the police! Get the crate to Bay Pawn & Loan.", carry bar "SALVAGE CRATE · take it to Bay Pawn & Loan (-7.5, -100) for $150 · 244 m". Delivered at (−7.5, −100) with `use()`: prompt `E · Hand in the salvage crate (+$150)` (`r16_ev_content_pawn.png`); `[r16] crate {"delivered":true,"at":[-7.5,-100],"pay":150,"money":450,"stars":0}` → money **300 → 450** (+$150). Unwitnessed pickup (worker not in view or not facing) gives no stars by the same check (not run).

**Lost wallet (211, 14, 10:00–18:00)** — pays **$85**; risk **1 star** if the owner sees you. Prompt `E · Pick up the wallet` (`r16_ev_content_wallet.png`). Owner 8.4 m away, looking: `[r16] wallet {"cash":85,"ownerDistM":8.4,"ownerFacingDot":0.98,"ownerLooking":true,"othersInSight":0,"witnessed":true,"stars":1,"money":385}` → `walletWitnessed {"wanted":1,"timer":6,"money":385,…}` (**+$85, 1 star**). Clean pickup (owner at (235, 36), facing away, 32.8 m): `walletClean {"wanted":0,"money":385,"last":{"cash":85,"ownerDistM":32.8,"ownerFacingDot":-0.61,"ownerLooking":false,"witnessed":false,"stars":0,"money":385}}` (**+$85, 0 stars**).

---

## 7. What changed

- `public/round16.js` (new): all Update 17 systems, `[r16]` log ring, DOM layers (bubbles, prompt, escape banner, air banner), debug helpers in `window.__game.r16`.
- `public/game.js`: R16 hooks (`policeSeesPlayer` hide, silenced-shot witness hook, silenced miss-shot report skipped, cuff hand-over in `updateFootCops`, R16 context), `APP_VERSION` 2.6.0.
- `public/round7.js`: R7 traffic AI lets a car that committed to passing a jam keep going (skips queued cars, `r16PassT`). `public/life.js`: poses `point`, `shout`.
- `public/download/index.html`: Update 17 · v2.6.0, new size, SHA-256, highlights. `public/index.html` is unchanged. `tools/build-desktop.cjs` already lists `round16.js`. `shots/v21-EVIDENCE.md`: this file.

## 8. What is not proven

1. **Windows:** everything ran in Linux Electron with the same `resources/app/web` payload as the zip; the zip was built and its contents checked, not launched on Windows.
2. **Real GPU / 60 fps / High tier:** no GPU here (SwiftShader); all runs at Low tier, 1.2–2.8 fps (HUD); High tier not run this round; no hardware frame rate measured.
3. **Physical controller** (none connected) and **sound by ear** (siren, radio call and shouts were checked as log lines and bubbles).
4. **Free-play rates:** some numbers come from placed props and staged people (recognition window with 20 placed people; 10 placed cars; stalled car via `stallAt`; officer via `copAt`; cordon via `cordonNow()`; helicopter held with `airPin`; escape with a kept patrol at 148 m). Shipped are the reaction and the logging; counts depend on who is on the street.
5. **Random or untested cases:** the dice sequence is random (logged run: 3 losses, 1 win); the unwitnessed crate, crashes outside 15–43 km/h and hits on moving cars were not run.
6. **Low-tier traffic on screen:** screenshots show 1–3 cars; the counts in the tables are the whole city fleet. **`escape.cleared`** keeps the last clear record until the next clear (§3 note).

---

## 9. Files

- Logs: `build/logs/r16_ev_{traffic1,argue,peds,stealth,police,tod,content}.out`, `r17_build.out`, `r17_upload_prev.out`, `r17_upload_prod.out`.
- Scripts: `build/research/sc_r16_ev_{traffic1,argue,peds,stealth,police,tod,content}.cjs` (`node tools/r3.cjs <script> low 1`).
- Shots (`shots/`): `r16_ev_siren_pull.png`, `r16_ev_jam_{queue,pass,clear}.png`, `r16_ev_argue_{1_out,2_walk,3_line1,4_line2,5_line3,6_back,7_back_in,8_driveoff}.png`, `r16_ev_recognise.png`, `r16_ev_react_{gun,body,pavement}.png`, `r16_ev_night_crowd.png`, `r16_ev_stealth_{seen,shadow,cover}.png`, `r16_ev_silenced_{witness,alone}.png`, `r16_ev_police_{shout,cuff}.png`, `r16_ev_cordon.png`, `r16_ev_air_night.png`, `r16_ev_escape_{timer,cleared}.png`, `r16_ev_tod_{morning_rush,midday,evening,late_night}.png`, `r16_ev_content_{dice,crate,crate_witness,pawn,wallet}.png`.
