# Update 18 (v2.7.0) — "The Big Scores": evidence

Numbers below come from `build/logs/r17_ev_*.out`; pictures are `shots/r17_ev_*.png`. Every run ended with `errs []` (no uncaught errors, no console errors).

## 0. Build, live file, method

- Zip `ViceHarbor-Windows-x64.zip`: **219,421,050 bytes (209.3 MiB)**, SHA-256 `fe1f7fa154fd0af7e9a62a204b69944bcba7166ca24e5fc039da0137b61343cf` (Electron 45.8.2, Windows x64).
- Live page https://vice-harbor-75dm0r.freebuff.site/download/ shows `Update 18 · v2.7.0`, `219,421,050 bytes (209.3 MiB)`, the same SHA-256 and the Update 18 highlights. The live zip was downloaded again, hashed and removed: 219,421,050 bytes, sha256 `fe1f7fa1…43cf` — same as the local build; it holds `resources/app/web/round17.js`. Live `/round17.js` has `createRound17` (93,184 bytes). The temporary upload relay is gone (`POST /__upload/init` → 404; `worker.js` has 0 `__upload`).
- Code: new `public/round17.js` (`createRound17`), wired in `public/game.js` (tick, phone STORY tab, E-key handler, cutscene, `__game.r17`), APP_VERSION `2.7.0`; build scripts include `round17.js`; `public/index.html` was not edited.

**Method (read before the timelines).**
- Harness: `node tools/r3.cjs build/research/sc_r17_ev_*.cjs low 1` starts the packaged Electron payload (Linux x64 build of the same app files packed into the Windows zip, pages from `viceharbor://game/`) in Xvfb with software GL, Low quality, 1.2–2.4 fps on screen (FPS overlay visible in shots). One Electron at a time.
- Scripted input: real key events (`KeyE` for every action), real DOM clicks for phone STORY tab and board buttons, `skipDialogue()`/`skipCut()` for dialogue.
- Driving: `r17.drive`/`r17.drivePath` set real key state (`keys.KeyW/A/S/D`) for a scripted heading and call the game's own per-frame functions (`updatePlayerBoat`, `updatePlayerGroundVehicle`, `updateTraffic`) at 30 Hz. No car/boat position is set by hand while driving; `tpCar` was not used.
- Timers: `r17.sim(sec, 1/30, opts)` runs the game's own `tick(dt)` at fixed 30 Hz (plus `updateTraffic`/`updatePeds`/`updatePolice` when asked). Waits and holds are fast-forwarded this way; no timer value is changed.
- **Teleports (staged):** each `r17.tp(x,z,yaw)` logs `[r17] tp {"x":…,"z":…}`. Used to move the on-foot player between stations (walking 60–80 m at 1.4 fps is not practical). Every `tp` is in the raw logs.
- **Real play:** all E actions, the boat run to the ring, hotwiring, crane holds, getting into vehicles, the three showroom-to-buyer drives, the truck drive over the bridge, phone/board clicks, dialogue skips, the police cuff, the fail triggers.

## 1. Two chapters after the finale

1. **Chapter 9 "The Offer"** (`r17_ev_bank.out`): phone STORY tab → click `s9` → marker (236.6, 27.6) → walk prompt `st_talk "E · Talk to Nina"` → E → cinema, `NINA` "So you're the one who walked off with the Crown ledger…" (`r17_ev_story_s9_dialogue1.png`); skip → `YOU` "I'm listening." (`r17_ev_story_s9_dialogue2.png`); after 4 lines `story_done {id:"s9", pay:500, first:true, money:1000, unlocks:["bank","marina"]}`.
2. **Chapter 10 "The Manifest"** (`r17_ev_ship.out`): click `s10` → marker (343, 73) → E → `MARTA` line 1, `YOU` "Boat in at night. Find the right container. Crane it onto a truck.", 4 lines → `story_done {id:"s10", pay:1000, first:true, money:1500, unlocks:["ship"]}`.
3. **Moved meeting point:** R8's Marta ped at (357.4, 103.2) stood inside the `shop` collider (x 347–360, z 92–106, h 5) — the shot showed a grey wall. `round17.js` now meets on open Pier 9 quay at (343, 73) with an R17 Marta actor, and plays the four lines with the same per-line cutscene push-in as R8. Re-shot via story replay (`r17_ev_s10.out`): `E · Talk to Marta` (`r17_ev_story_s10_marker.png`), `MARTA` over-shoulder with the bay and bridge (`r17_ev_story_s10_dialogue1.png`), reverse two-shot (`…dialogue2.png`), last `MARTA` line (`…dialogue3.png`), `errs []`. The first-time +$1,000 used the old spot; the pay/unlock code is the same path.

## 2. Planning board

4. Board opens from the phone STORY tab with real clicks and shows pay formula, three choice groups, best-run note, Close / START HEIST. Bank: `board_open {front, solo, turbo}` → click `crew=mara`, click `tools=turbo` → `board_pick` ×2 → `board_go {entry:"front", crew:"mara", tools:"turbo"}` (`r17_ev_bank_03_board.png`, `_04_board_picked.png`). Ship: `board_go {boat, dex, grinder}` (`r17_ev_ship_02_board_picked.png`). Marina A: `{side, rico, jim}` (`r17_ev_marina_02_board_picked.png`); Marina B: `{front, solo, programmer}` (`r17_ev_marinab_01_board_picked.png`).
5. **Plan stays visible in the run** (HUD `PLAN · …`): `front doors · Mara Quinn (12%) · turbo drill` (`r17_ev_bank_05_start.png`), `boat entry · Dex Callahan (10%) · angle grinder` (`r17_ev_ship_09_truck_loaded.png`), `side door · Rico Vega (10%) · slim jim` (`r17_ev_marina_03_start.png`), `front shutter · no crew · key programmer` (`r17_ev_marinab_04_rival_ram.png`).
6. **Choices change the mission** (logged): entry changes start point, hostage count (3 front / 2 alley), alarm-panel hold (5 s / 3 s), boat stage; crew adds the crew action and cut; tools change drill time (turbo 11 s / silent 22 s), lock cut (grinder 2 s + noise / bolt cutters 4 s), hotwire (slim jim 4 s / key programmer 1.5 s + showroom alarm, which makes rival waves come a car earlier).

## 3. HEIST 1 — THE BANK

### 3a. Gold: front doors + Mara Quinn + turbo drill + roof chopper (`r17_ev_bank.out`)
7. `start {heist:"bank", plan:{front,mara,turbo}, crew:"Mara Quinn", cut:0.12, crewFee:600, stages:["casing","keycard","alarm","drill","exit"]}`; `crew_join {who:"Mara Quinn", action:"holds the lobby door", at:[-8.1,21.2], d:4.6}`; HUD `STAGE 1/5 · CASE THE BRANCH … PLAN · front doors · Mara Quinn (12%) · turbo drill` (`r17_ev_bank_05_start.png`).
8. Casing (ring 10 s): → `cased {s:10, at:[-7.2,33.4], manager:[-7.6,27.4], panel:[-8.35,22.3], vault:[-17.4,20.6], exits:["front doors","roof"]}` (`r17_ev_bank_06_casing.png`).
9. Key card: prompt `b_keycard "E · Lift the key card from the bank manager"` (`r17_ev_bank_07_keycard_prompt.png`), E → `keycard {from:"bank manager", at:[-7.6,27.4], has:["alarm panel","vault drill"]}`.
10. Alarm panel: prompt `b_panel "…(5 s)"` → E → `hold {kind:"b_panel", dur:5}`, "Disabling the alarm panel… 2.7 / 5 s" (`r17_ev_bank_09_panel_hold.png`) → `alarm_panel {disabled:true, s:5, entry:"front"}`.
11. Vault drill: prompt `b_vault "E · Start the vault drill — turbo 11 s"` (`r17_ev_bank_10_vault_prompt.png`) → E → `drill_start {tool:"turbo", dur:11, alarmWhileDrilling:true}`.
12. Police wait outside: `police {arrived:3, cruisers:1, waiting:true, at:[[-3.6,17.2],[-3.4,20],[-3.6,22.8]], calm:0, of:3, t:29.6}` (`r17_ev_bank_11_police_waiting.png`); message "VCPD is outside! Officers hold the cordon…".
13. Hostages: E on hostage 1 → `hostage {i:1, calmed:true, calm:1, of:3, t:32.7}`; E on hostage 2 → `hostage {i:2, calm:2, of:3, t:33.5}` (`r17_ev_bank_12_hostage_prompt.png`).
14. **Crew action:** `drill_done {drillS:11, tool:"turbo"}` → `crew {who:"Mara Quinn", act:"holds the lobby door", also:"calms a hostage", hostageCalmed:1, calm:3, of:3, t:36.6}` → stage 5/5 exit, prompts "E · Walk out the front doors — under fire" / "E · Climb the fire escape — chopper waiting on the roof" (`r17_ev_bank_13_vault_open.png`).
15. Roof exit: E on the ladder → `exit {by:"roof", chopper:true, cutscene:true, calm:3, of:3}`; cutscene `ROOF EXIT`, chopper at the bank sign (`r17_ev_bank_15_roof_chopper.png`) → `done {pay:8360, rating:"gold", time:39.6, calm:3, of:3, drillS:11}` (`r17_ev_bank_16_done_gold.png`: $5,000 + drill speed $1,800 + 3 calm $2,100 + roof $600 − Mara 12% = $8,360).

### 3b. Solo + turbo + roof (`r17_ev_bank_cut.out`)
16. `start {front, solo, turbo}` → five E stations → three hostages calmed during the drill (`hostage i:1,2,3 … calm:3 of:3`, t 20.6/21.4/22.1) → `police … calm:3 of:3` → `drill_done {drillS:11}` → `exit {by:"roof", cutscene:true, calm:3}` → `done {pay:9500, rating:"gold", time:32.8}` (`r17_ev_bank_19_done_silver.png` — name says silver, card shows **$9,500 GOLD**); chopper cutscene without subtitle so R12's dialogue camera no longer overrides the shot camera (`r17_ev_bank_18_roof_chopper.png`).

### 3c. Fail states, reason + cost (`r17_ev_bankf.out`)
17. **Alarm too early:** at the vault during stage `alarm` the prompt is `b_vault_raw "E · Start the vault drill — the alarm panel is still ARMED"` (`r17_ev_bankf_01_alarm_armed_prompt.png`) → E → `fail {reason:"alarm too early", detail:"The drill hit the live alarm circuit — VCPD swarmed the bank before the vault opened.", stage:3, cost:{crewFee:0, fine:600, total:600}}` (`r17_ev_bankf_02_alarm_too_early.png`).
18. **Crew abandoned:** front + Mara, `crew_join … d:4.6`, then (62, 25), 69.7 m away → `fail {reason:"crew abandoned", detail:"Mara Quinn was left behind at the job site (70 m away).", stage:1, cost:{crewFee:600, fine:200, total:800}, dist:69.7}` (`r17_ev_bankf_03_crew_abandoned.png`).
19. **Caught:** `setWanted(2)` + a VCPD officer on foot at 2.5 m; base `updateFootCops` walks in and cuffs (0.95 s) → `startArrest` → `fail {reason:"caught", detail:"VCPD put you in cuffs on the job.", stage:1, cost:{crewFee:0, fine:200, total:200}, wanted:2}` (`r17_ev_bankf_04_caught.png`).
20. **Killed:** health to 0 in the heist → `fail {reason:"killed", detail:"You bled out on the job.", stage:1, cost:{fine:200, total:200}, hp:0}` (`r17_ev_bankf_05_killed.png`).

### 3d. Alley + solo + silent drill, front doors under fire (`r17_ev_bankf.out`)
21. `start {alley, solo, silent}` → casing → keycard → `b_panel … (3 s)` → `alarm_panel {s:3, entry:"alley"}` → `drill_start {tool:"silent", dur:22, alarmWhileDrilling:false}`; `police` flag false at drillT 5.8 s (officers come when the vault opens) → E on hostage 1 → `hostage {i:1, calm:1, of:2}` (`r17_ev_bankb_01_alley_start.png`, `_02_silent_drill.png`).
22. `drill_done {drillS:22, tool:"silent"}` → `police {arrived:3, calm:1, of:2}` → E at `b_door` → `exit {by:"front doors", underFire:true, calm:1, of:2}` → stage "getaway" → 7 `fire` events, 5 hits (`{shots:1,hits:1,hp:93}` … `{shots:7,hits:5,hp:65}`, `r17_ev_bankb_03_under_fire.png`) → E at `b_car "E · Get in the getaway car"` → `done {pay:6180, rating:"bronze", time:48.1, calm:1, of:2, drillS:22, drillBonus:480}` (`r17_ev_bankb_04_done_bronze.png`: $5,000 + $480 + $700 = $6,180, one calm short of silver $6,200).

## 4. HEIST 2 — THE CARGO SHIP (Vice Docks) (`r17_ev_ship.out`)

23. Plan boat entry + Dex Callahan + angle grinder: `start {crew:"Dex Callahan", cut:0.10, crewFee:700, stages:["boat","containers","open","crane","bridge"]}`, HUD `STAGE 1/5 · NIGHT ENTRY BY BOAT` (`r17_ev_ship_03_boat_start.png`).
24. **Boat (real key-driven):** `drive(300, 80.5)` from (298, 98) → prompt `s_tie "E · Tie up at the Pier 9 steps — climb onto the quay"` (`r17_ev_ship_04_boat_ring.png`) → E → `boat {tiedAt:[300,78], ringDistM:2.1, from:[298,98], climbedTo:[339,67]}` → stage 2/5.
25. **Dex radio (crew action):** `crew {who:"Dex Callahan", act:"radios the manifest", container:"C4", serial:"VH-4417", savedChecks:3}`; C4 plate turns green (`r17_ev_ship_05_containers_c4.png`); E at C4 (`s_open "E · Open container C4 — Dex's tip (manifest VH-4417)"`) → `manifest {container:"C4", correct:true, via:"Dex radio", checks:0}` → stage 3/5 open.
26. **Lock:** E (`s_cut "…angle grinder 2 s (loud)"`) → "Cutting the lock with the grinder… 1.4 / 2 s" (`r17_ev_ship_06_grinder.png`) → `container_open {container:"C4", tool:"grinder", s:2}` → `noise {tool:"grinder", guardsHeard:1}` → stage 4/5 crane.
27. **Guard G3 silenced:** at (412.0, 44.3) behind the guard the prompt is `s_td "E · Take down guard G3 — silent"` (`r17_ev_ship_07_guard_g3_prompt.png`) → E → `takedown {guard:"G3", at:[412,46.6], silent:true, silenced:1, witnesses:0}`; HUD "guards silenced 1".
28. **Crane ×2:** E at the crane box → "Crane lifting crate 1… 5.6 / 10 s" (`r17_ev_ship_08_crane_lift.png`) → `crane {crate:1, from:"C4", to:"truck", s:10, at:[423,50]}` → E → `crane {crate:2, from:"C2", to:"truck", s:8}` → prompt `s_truck "E · Get in the truck and drive out"` → E → `truck {crates:2, at:[423,50]}` (`r17_ev_ship_09_truck_loaded.png`: 2 crates on the truck, HUD `Crates on the truck 2/2 · witnesses 0 · guards silenced 1`).
29. **Chase, Dex blocks C1 (crew action):** `crew {who:"Dex Callahan", act:"drives the getaway blocker", rams:"Cruiser C1 at the dock gate", blocked:1}`; `chase {cruisers:2, blockedByCrew:1, pursuing:1, start:[[423,30],[423,16]], checkpoint:[262,120]}`; HUD `STAGE 5/5 · BRIDGE CHASE … Crates 2 · cruisers pursuing 1`.
30. **Truck (real key-driven, traffic on):** Quay Road, Dockside Way, Harbor Bridge → `r17_ev_ship_10_chase.png` (truck at (419.5, 124.5), C2 behind, C1 at (423, 30) blocked). C2 rammed 14 times (`ram {by:"C2", hits:1…14}`). Near (262, 120): `done {pay:8730, rating:"gold", time:113.6, crates:2, cargo:7900, witnesses:0, clean:1800, silenced:1, rams:14, cut:970, subtotal:9700}` (`r17_ev_ship_11_done_gold.png`: $6,500 + $1,400 + $1,800 − Dex 10% $970).

## 5. HEIST 3 — THE MARINA

### 5a. Gold: side door + Rico Vega + slim jim, 3 clean cars (`r17_ev_marina.out`)
31. Plan side door + Rico + slim jim (`r17_ev_marina_02_board_picked.png`); HUD `STAGE 1/4 · ENTER THE SHOWROOM … Cars wired 0/3 · gate locked · PLAN · side door · Rico Vega (10%) · slim jim` (`r17_ev_marina_03_start.png`).
32. E at the side door → `enter {by:"side door", at:[397.8,88], cars:3, gate:"locked"}`; glass showroom, three cars in yellow bays, gate bar and sign (`r17_ev_marina_04_showroom.png`).
33. Hotwire: E on car 1 → "Hotwiring car 1… 2.6 / 4 s" (`r17_ev_marina_05_hotwire.png`) → `hotwire {car:1, tool:"jim", s:4, wired:1, at:[401,68]}`; cars 2 and 3 the same (`wired:2`, `wired:3`) → stage 3/4 gate.
34. **Gate — Rico cracks it (crew action):** the player never touches the gate box: `crew {who:"Rico Vega", act:"cracks the gate lock", also:"jams the rivals at the gate for 10 s each", s:1, at:[414.2,74.4]}` → `gate {open:true, by:"Rico Vega (crew)", s:1}` → stage 4/4 deliver (`r17_ev_marina_06_gate_open.png`: bar up, Rico by the gate box).
35. Deliver car 1: E → `getin {car:1}`, scripted key drive through the gate to the buyer ring (420.6, 99) with traffic → `deliver {car:1, quality:"clean", damage:0, pays:2600, rivalRams:0, delivered:1, t:27.8}` (`r17_ev_marina_07_car1_out.png`, `_08_car1_buyer.png`).
36. Deliver car 2: `deliver {car:2, quality:"clean", damage:0, pays:2600, delivered:2, t:35.9}` → `rival_wave {wave:2, etaS:10, after:"car 2", delayedByCrew:10}` and `rival_wave {wave:3, etaS:10, after:"car 2", delayedByCrew:10}` (Rico's delay holds both waves; car 3 lands at t=43.7) (`r17_ev_marina_09_car2_buyer.png`).
37. Deliver car 3: `deliver {car:3, quality:"clean", damage:0, pays:2600, delivered:3, t:43.7}` → `done {pay:8100, rating:"gold", time:43.7, clean:3, damage:0, rams:[0,0,0], cut:900, subtotal:9000}` ($2,600 × 3 + $1,200 all clean − Rico 10% $900) (`r17_ev_marina_10_done_gold.png`).
38. Delivered cars park in a row beside the buyer (slots (416.6, 91.0 / 94.2 / 97.4)); before this fix the second car blocked the lane and a scripted third car could not get in.

### 5b. Front shutter + solo + key programmer — rivals, rams, lower pay (`r17_ev_marinab.out`)
39. `enter {by:"front shutter"}` → `hotwire {car:1, tool:"programmer", s:1.5}` → `alarm {by:"key programmer", effect:"rivals come a car earlier"}` → cars 2, 3 at 1.5 s each → gate (no Rico): `m_gate "E · Break the gate lock — 8 s"` (`r17_ev_marinab_02_gate_prompt.png`) → E → "Breaking the gate lock… 4.3 / 8 s" (`…_03_gate_hold.png`) → `gate {open:true, by:"player", s:8}`.
40. `deliver {car:1, clean, pays:2600}` → `rival_wave {wave:2, etaS:0.5, after:"car 1", delayedByCrew:0}` → `rival {id:"R1", spawnedAt:[421,113]}`; `ram {by:"R1", car:2, damage:16, ramsOnCar:1}` then `{damage:32, ramsOnCar:2}` → `deliver {car:2, quality:"used", damage:32, pays:1500, rivalRams:2}` (`r17_ev_marinab_04_rival_ram.png`) → `rival_wave {wave:3, etaS:0.5, after:"car 2"}` → `rival {id:"R2", spawnedAt:[421,106]}`.
41. Car 3 takes 6 more rams → `deliver {car:3, quality:"scrap", damage:96, pays:500, rivalRams:6}` → `done {pay:4600, rating:"bronze", time:45.4, clean:1, damage:128, rams:[0,2,6]}` = $2,600 + $1,500 + $500, no clean bonus (`r17_ev_marinab_05_done.png`).

## 6. Replay list in the phone STORY tab

42. After the bank gold run the row reads `THE BANK · Harbor Bank — Best pay $8,360 · best time 0:40 · rating GOLD · 1 run — Replay` (`r17_ev_bank_17_replay_list.png`).
43. Clean list after the solo bank run (`r17_ev_bank_20_replay_list.png`): `THE BANK … Best pay $9,500 · best time 0:33 · rating GOLD · 1 run — Replay`; locked heists show their reason (`r17_ev_bank_02_phone_story.png`: ship "Play the new chapter \"The Manifest\" first.").
44. Ship list (`r17_ev_ship_12_replay_list.png`): `THE CARGO SHIP · Marta's Star — Best pay $8,730 · best time 1:54 · rating GOLD · 1 run — Replay`. Marina list (`r17_ev_marina_11_replay_list.png`): `THE MARINA — Best pay $8,100 · best time 0:44 · rating GOLD · 1 run — Replay`. Saved state is `r17.heists` (`bestPay, bestTime, rating, runs, last {pay,time,rating,plan}`).

## 7. What is NOT proven

- **Windows:** the zip was not run on Windows; the runs used the packaged Electron payload for Linux x64 with the same `resources/app/web` files. Windows behaviour (SmartScreen, window, pointer lock, first launch) is untested here.
- **Real GPU at 60 fps:** all runs rendered in Xvfb with software GL at Low quality, 1.2–2.4 fps (FPS overlay in the shots). No frame-rate claim is made for a real GPU.
- **Physical controller:** only keyboard/mouse input (E key, phone/board clicks). No gamepad used.
- **Sound by ear:** not heard. No sound added this round.
- **Not exercised in the evidence runs:** ship hi-vis vest entry and bolt cutters (flow tests only); "caught" uses the base cuff logic with a VCPD officer placed 2.5 m away (not a full foot chase); "killed" used `hurt(500)`; "crew abandoned" used a teleport 70 m away; "alarm too early" started the drill from the vault during the alarm stage; weather was not part of the heists.
- **Teleports:** all on-foot repositioning between stations was staged (`tp`); no fail state was caused by a teleport except "crew abandoned" (its purpose).
- **s10:** the camera shots after the meeting-point move are from a story replay; first-time +$1,000 is in `r17_ev_ship.out`.
- **Ship truck:** the scripted truck scraped the corner at (419.6, 124.5) for about 20 s while C2 rammed it 14 times; it still finished in 1:54. A human driver should not scrape there.
- **Marina run A:** car 3 is delivered before Rico's 10 s delay expires, so rival cars are only seen (and ram cars) in run B.

## 8. Screenshots (`shots/`)

- Story: `r17_ev_bank_01_phone_story_locked`, `r17_ev_story_s9_marker`, `r17_ev_story_s9_dialogue1/2`, `r17_ev_bank_02_phone_story`, `r17_ev_ship_01_phone_story`, `r17_ev_story_s10_marker`, `r17_ev_story_s10_dialogue1/2/3`, `r17_ev_story_s10_after`.
- Bank: `r17_ev_bank_03_board`, `04_board_picked`, `05_start`, `06_casing`, `07_keycard_prompt`, `08_panel_prompt`, `09_panel_hold`, `10_vault_prompt`, `11_police_waiting`, `12_hostage_prompt`, `13_vault_open`, `14_ladder_prompt`, `15_roof_chopper`, `16_done_gold`, `17_replay_list`, `18_roof_chopper`, `19_done_silver`, `20_replay_list`.
- Bank fails / run B: `r17_ev_bankf_01_alarm_armed_prompt`, `02_alarm_too_early`, `03_crew_abandoned`, `04_caught`, `05_killed`; `r17_ev_bankb_01_alley_start`, `02_silent_drill`, `03_under_fire`, `04_done_bronze`.
- Ship: `r17_ev_ship_02_board_picked`, `03_boat_start`, `04_boat_ring`, `05_containers_c4`, `06_grinder`, `07_guard_g3_prompt`, `08_crane_lift`, `09_truck_loaded`, `10_chase`, `11_done_gold`, `12_replay_list`.
- Marina: `r17_ev_marina_02_board_picked`, `03_start`, `04_showroom`, `05_hotwire`, `06_gate_open`, `07_car1_out`, `08_car1_buyer`, `09_car2_buyer`, `10_done_gold`, `11_replay_list`; `r17_ev_marinab_01_board_picked`, `02_gate_prompt`, `03_gate_hold`, `04_rival_ram`, `05_done`, `06_replay_list`.

## 9. Zip and what Amrit must do

- Download page: https://vice-harbor-75dm0r.freebuff.site/download/ (GitHub tag `v2.7.0` links to it; no zip is attached).
- Zip: `ViceHarbor-Windows-x64.zip` — 219,421,050 bytes (209.3 MiB) — SHA-256 `fe1f7fa154fd0af7e9a62a204b69944bcba7166ca24e5fc039da0137b61343cf` (live file checked).
- Amrit: open the download page, click the green button, unzip the whole folder on the Windows PC, run `ViceHarbor.exe` (More info → Run anyway if SmartScreen warns), load a save that has finished the finale (or play it), open the phone STORY tab (P), play chapter 9 "The Offer" and chapter 10 "The Manifest", then plan and run the three heists from the board. Please report: Windows launch, pointer lock/board clicks, real-GPU frame rate, and whether the heist timings feel right with a real keyboard.
