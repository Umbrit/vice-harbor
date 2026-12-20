# Vice Harbor - Windows Desktop App

Update 9 (v1.8.0), "The Long Haul", is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (218,518,605 bytes / 208.4 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v1.8.0

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: `ViceHarbor.exe --debug` keeps the performance readout (fps, ms, draw calls, triangles, quality tier) on. It can also be switched on in the pause menu (Esc) under Performance overlay.
5. Optional: `ViceHarbor.exe --benchmark` runs the fixed benchmark route (six stops - four city stops plus Harbor Bridge and Docks yard - at low, medium, high and ultra) and saves `ViceHarbor-benchmark.json` to your Documents folder.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 9 (v1.8.0) - "The Long Haul"

### A three-act story

- **Act I - Bad Debts (the city):** Marta Quinn introduces you to the courier job; it goes wrong and VCPD Captain Brennan turns up with your name on a ledger. Three chapters: Quiet Money, Rico's Raid, Brennan's Price.
- **Act II - Across the Bridge (Vice Docks, marina, airfield):** the docks, marina and airfield push the story. The Crown Job and the Vice Docks Night Haul are now story chapters, not separate errands: The Tail, Overwatch, Night Haul, The Crown Job.
- **Act III - The Long Haul:** one multi-stage finale that uses the Harbor Bridge, the docks, a boat and a plane in a single run, then ends on a choice that changes both the payout and the ending line.

| # | Act | Chapter | Type | Payout | What you do |
|--:|---|---|---|---:|---|
| 1 | I - Bad Debts (city) | Quiet Money | Quiet steal | $1,800 | Crouch (C) and lift the black ledger from Rico's courier car past a walking guard. Spotted = fail. |
| 2 | I | Rico's Raid | Loud shoot-out | $2,500 | VCPD raids Rico's lockup: drop 3 officers on foot, then lose the heat (0 stars). |
| 3 | I | Brennan's Price | Timed car chase (150 s) | $3,000 | Take Capt. Brennan's evidence box at the Cab Stand and outrun his crew car to the Crown back lot. |
| 4 | II - Across the Bridge | The Tail | Stake-out | $3,500 | Follow Brennan's bagman from Dockside Way over the Harbor Bridge to the Crown; closer than 12 m = spotted = fail. |
| 5 | II | Overwatch | Overwatch leg | $3,200 | Hold the container stack at the docks (stay within 17 m) and drop 3 officers on foot during Rico's handoff. |
| 6 | II | Night Haul | Vice Docks job (crate run) | $5,500 | The existing Vice Docks crate run, now a story chapter: Quayside Garage -> Docks Airfield hangar -> Bayside Tuning. |
| 7 | II | The Crown Job | Crown heist (planning board) | heist payout | The existing Crown Job, now a story chapter: pick an approach on the board, crack the vault, drop the bags. |
| 8 | III - The Long Haul | The Long Haul | Finale: drive, boat, plane, choice | $12,000 or $22,000 | Bonded case at Rico's lockup -> over the Harbor Bridge to Dockside Warehouse -> swap for the ledger -> boat keys at Pier 9 -> two bay gates with the VCPD boat on your wake -> getaway car to the Docks Airfield Cessna -> fly to Mango Grove and land -> choose who gets the ledger. |

Ending choice at Mango Grove: **1 - hand the ledger to Brennan** pays a clean $12,000 ("ENDING - PAID OFF"); **2 - keep it and sell it** pays $22,000 and burns a captain ("ENDING - BURNED").

### Cutscenes, dialogue and the phone

- Dialogue is real back-and-forth with named speakers (MARTA, RICO, CAPT. BRENNAN, NINA, YOU) shown like a crime game: letterboxed camera, slow push-in on the speaker, one subtitle line at a time, skippable with Space, Enter, E or a click. Act title cards open Acts I and II.
- Each chapter opens with its own short dialogue and reason; the mission goal, distance and timer stay on screen in the HUD line.
- The phone (P) has a new **STORY** tab: it shows the act you are in (YOU ARE HERE), every chapter with its state (done / you are here / locked), what it pays, the job type, and Replay for cleared chapters. The JOBS tab shows the current chapter at the top.

### Proved in screenshots (not just code)

- An officer on foot out of a cruiser, gun drawn and firing, and the player being cuffed and walked to the cruiser ("VCPD: Into the car.").
- A traffic wreck: two stopped cars and the hit driver out arguing, then fleeing after the second hit.
- A far-side car braking and pulling over for a police car with lights on.
- Pedestrians running and taking cover when a gunshot alarm fires.
- Police units routing on Hills Road and at the marina.
- The VCPD boat in frame chasing on open water during the finale's boat leg.

### Audio fired by its real trigger

| Sound | Loop / one-shot | Event that fired it | Mixer evidence |
|---|---|---|---|
| siren | loop | Chase siren: turns ON when wanted > 0 and a VCPD cruiser is within 80 m of the player (routing/proofs runs) | trig: loop / siren / ON - chase siren loop, wanted>0 with a cruiser within 80 m (gain 0.047); mixer loop gain 0.43-0.86; logs off when no cruiser near |
| police boat | loop | VCPD police boat spawns on the finale boat leg (stage 4, after boarding the boat at Pier 9) and chases the player in the bay | trig: loop / police boat / ON - police boat engine loop, VCPD boat chasing you on the water (gain 0.127); mixer loop gain 0.63-1.00 at 7.7 m (finale log 13:03:12) |
| crowd panic | one-shot | Gunshot alarm among far-side pedestrians (r7Alarm gunshot at the Vice Docks strip) | trig: one-shot / crowd panic / vol 0.19, voices 6 (alarm: gunshot/fight near far-side people) |
| thunder | one-shot | Lightning strike during a storm (setWeather storm) | trig: one-shot / thunder / lightning strike, power 1, delay 0.5 |
| car horn | one-shot | Traffic car blocked in its lane by the player's car (also H key) | trig: one-shot / car horn / car horn, dist 1 m (blocked in lane / H key) |

### Performance

- Low tier worst stop 241 draw calls (target under 250); High tier worst stop 381 draw calls (target under 620). No new world geometry was added this round.

## Earlier (Update 8, v1.7.0)

Police chases with boxing cars, roadblocks, spikes, helicopter and foot officers; VCPD boat; living traffic (lanes, indicators, honking, pulling over, damage); scheduled far-side people and reactions; moving clouds, storms and lightning; interiors enterable and leavable; Bridge Run, Pilot Shuttle, Night Haul.

## Measured frame cost (benchmark route)

Measured in the build VM with `ViceHarbor.exe --benchmark` (software GL, 1280x720, 6 frames per stop, fresh profile). Frame rates in this VM are 0.4-2.4 fps because there is no GPU; draw calls and triangles are the numbers that matter.

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under target |
|---|---|--:|--:|--:|---|
| low | Downtown street | 219 | 306 | 287,256 | yes (250 / 450,000) |
| low | Central junction | 203 | 302 | 334,231 | yes (250 / 450,000) |
| low | Harbor row | 213 | 295 | 366,565 | yes (250 / 450,000) |
| low | Vice Beach promenade | 125 | 172 | 217,206 | yes (250 / 450,000) |
| low | Harbor Bridge | 202 | 259 | 369,859 | yes (250 / 450,000) |
| low | Docks yard | 241 | 312 | 318,331 | yes (250 / 450,000) |
| medium | Downtown street | 330 | 456 | 476,019 | yes (450 / 700,000) |
| medium | Central junction | 273 | 414 | 481,133 | yes (450 / 700,000) |
| medium | Harbor row | 312 | 432 | 515,295 | yes (450 / 700,000) |
| medium | Vice Beach promenade | 198 | 283 | 348,843 | yes (450 / 700,000) |
| medium | Harbor Bridge | 236 | 311 | 426,189 | yes (450 / 700,000) |
| medium | Docks yard | 292 | 387 | 378,786 | yes (450 / 700,000) |
| high | Downtown street | 302 | 386 | 704,567 | yes (620 / 1,200,000) |
| high | Central junction | 280 | 368 | 761,985 | yes (620 / 1,200,000) |
| high | Harbor row | 309 | 396 | 742,608 | yes (620 / 1,200,000) |
| high | Vice Beach promenade | 381 | 485 | 669,373 | yes (620 / 1,200,000) |
| high | Harbor Bridge | 297 | 363 | 598,586 | yes (620 / 1,200,000) |
| high | Docks yard | 375 | 455 | 571,856 | yes (620 / 1,200,000) |
| ultra | Downtown street | 360 | 442 | 1,009,876 | yes (1,100 / 2,000,000) |
| ultra | Central junction | 326 | 404 | 1,017,015 | yes (1,100 / 2,000,000) |
| ultra | Harbor row | 378 | 466 | 906,627 | yes (1,100 / 2,000,000) |
| ultra | Vice Beach promenade | 420 | 509 | 772,572 | yes (1,100 / 2,000,000) |
| ultra | Harbor Bridge | 327 | 386 | 734,522 | yes (1,100 / 2,000,000) |
| ultra | Docks yard | 411 | 480 | 628,869 | yes (1,100 / 2,000,000) |

- **low** (target worst stop under 250 calls / 450,000 triangles): route average 200 calls, 315,574 triangles; highest stop 241 calls (Docks yard), max single frame 312 calls, 369,859 triangles - under target.
- **medium** (target worst stop under 450 calls / 700,000 triangles): route average 274 calls, 437,710 triangles; highest stop 330 calls (Downtown street), max single frame 456 calls, 515,295 triangles - under target.
- **high** (target worst stop under 620 calls / 1,200,000 triangles): route average 324 calls, 674,829 triangles; highest stop 381 calls (Vice Beach promenade), max single frame 485 calls, 761,985 triangles - under target.
- **ultra** (target worst stop under 1,100 calls / 2,000,000 triangles): route average 370 calls, 844,913 triangles; highest stop 420 calls (Vice Beach promenade), max single frame 509 calls, 1,017,015 triangles - under target.

SHA-256 of the zip: `5cd4bc682b966c84dc7ed16fbbfa43ff2165f71ef751d35d6d306e385da1b6e5`
