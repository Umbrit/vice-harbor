# Vice Harbor - Windows Desktop App

Update 15 (v2.4.0), "Diagnostics and Realism", is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (219,329,561 bytes / 209.2 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **SHA-256 of the zip:** `ba0b8950716517906d7cd063e276ecf5fcd4df2dd017f765e4069873dfad1081`
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v2.4.0
- **Evidence file (numbered proofs + before/after pictures):** shots/v19-EVIDENCE.md

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: `ViceHarbor.exe --report` runs the 30-second hardware report and saves `ViceHarbor-report.txt` and `ViceHarbor-report.json` to Documents (same as pause menu (Esc) -> Diagnostics & hardware report). `ViceHarbor.exe --debug` keeps the performance readout on.
5. Optional: `ViceHarbor.exe --benchmark` runs the fixed benchmark route (six outside stops plus 20 interiors at low, medium, high and ultra) and saves `ViceHarbor-benchmark.json` to your Documents folder.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 15 (v2.4.0) - "Diagnostics and Realism"

- **Diagnostics & hardware report:** pause menu (Esc) -> Diagnostics & hardware report, or `ViceHarbor.exe --report`. Fixed 30 s route: Downtown street on foot (10 s) -> Harbor Bridge driving (10 s) -> Vice Beach promenade on foot (10 s). Writes `ViceHarbor-report.json` + `ViceHarbor-report.txt` to Documents and shows the toast "Report saved to Documents".
- **Cars:** paint atlas normalised in all 9 GLB models (dark/bright door patches removed), mirror quads re-pointed to door paint, pickup wheels tucked under the arches (scale 0.82, inset 14 cm), near-detail radius cut (Low 4 -> 0.5 m, Medium 16 -> 5, High 13 -> 7, Ultra 18 -> 9) so parked/traffic cars use the smooth merged shell.
- **Night lighting:** lamp glow 2.8 -> 3.4, light pool 9.5 -> 11.5 m and opacity 0.28 -> 0.52, shop-window spill and neon road streaks (1 instanced mesh), car headlights 5 -> 7 intensity / 55 -> 62 m / wider cone, visible headlight beam cones at night (2 draw calls while driving).
- **Glass and facades:** storefront texture rebuilt (CAFE, MARKET, PHARMACY, RECORDS; tinted glass, lit interiors, dim cool pharmacy), UVs aligned to 4 m bays, window brightness range widened, teal/blue cool windows, more lit windows; Low-tier skyline draws the merged city at every tier (floating roofs fixed), skyline casts no shadows on Low.
- **Crowd and street life:** ped heights 0.86-1.13, builds 0.82-1.22, depths 0.86-1.12, per-ped walk cadence; 12-kind prop kit (281 props, 26,376 triangles, 1 draw call) on every city pavement every ~9.5 m, 42 awnings, 10 food carts.
- **Audio:** new player engine loop (4 gear steps, gain/pitch follow speed and throttle; measured idle 0.026/66.8 Hz -> throttle 0.059/129.4 Hz -> moving 0.061/140.8 Hz); falloff `1/(1+0.085d+0.0042d^2)`; grass park + boardwalk footsteps.
- **High tier on the build VM:** 0.28 fps walking, 0.61 fps driving (software GL, no GPU) - a High-tier playthrough was not possible here.
- **Benchmark:** see the table in `shots/v19-EVIDENCE.md` (Low outside draw calls average 217, peak 318; interiors worst 75).

## New in Update 14 (v2.3.0) - "Quality Control"

No new districts and no new story chapters. This round tested every system at the Low tier and fixed what was broken.

### Bugs fixed

1. **Apartment 4B exit blocked** - The chair collider sat in the Apartment 4B doorway, so walking out stopped at z 1.48 and E did nothing. The chair was moved to the side (-1.3, 3.66). Walked out with W: 2.1 m -> 2.78 m -> 3.97 m (prompt "Press E: Leave apartment") -> E -> outside at (5.9, 20).  
   Proof: shots/r13_before_apt.png, shots/r13_after_apt.png; build/logs/r13_proof_before.out, r13_proof_after.out
2. **Coat flat and cape-like from behind** - Replaced the three flat panels with one wrap-around coat shell plus a collar ring (single mesh). Before: a flat brown slab hanging off the back. After: the coat closes around the torso and waist, with a collar and a back seam.  
   Proof: shots/r13_before_coat_back.png / r13_after_coat_back.png, r13_before_coat_side.png / r13_after_coat_side.png, r13_before_coat_front.png / r13_after_coat_front.png
3. **Interior exit re-entry** - Leaving an interior (step out of the doorway) was read by the shop-door check as walking into the door, so the game put you straight back inside. A 1.5 m jump guard now zeroes the door velocity on the exit teleport. 20 of 20 interiors walked to their Leave spot with W and left with E; 9 shop doors entered and exited with E held across a frame.  
   Proof: build/logs/r13_interiors.out, r13_doors9.out, r13_door2.out
4. **Poses snapped** - Crouch went from stand to crouch in one frame (scale y 1 -> 0.74) and reverse facing jumped by pi in one frame. Poses now ease over 0.16 s (crouch 3.14 -> 0.14 -> 0 rad at 10 rad/s).  
   Proof: shots/r13_before_pose.png / r13_after_pose.png, r13_before_turn.png / r13_after_turn.png; build/logs/r13_pose_before.out, r13_pose_after.out
5. **Feet sliding on turns** - The body and the move direction turned at up to 0.78-0.93 rad in one frame on the street. Turns are now capped at 10 rad/s outside (12 rad/s indoors, eased), and the stride is shortened by 30% while turning hard, so the feet do not skate round.  
   Proof: shots/r13_before_turn.png / r13_after_turn.png; build/logs/r13_pose_after.out
6. **Photo mode key did nothing from normal play** - F2 was only handled once photo mode was already on. The keydown handler now enters photo mode from gameplay, and the photo key handler accepts the Enter/Esc/ F2 keys in photo mode. F2 toggles in and out; saved 1280x720 PNG.  
   Proof: build/logs/r13_selftest_fix2.out, shots/r13_selftest_photo.png, shots/r13_photo_saved.png
7. **Street event actors leaked GPU memory** - The 16-minute stability run showed the JS heap flat (244.8 -> 231.2 MB) but geometries 302 -> 975 and textures 781 -> 1606. A one-action-at-a-time attribution run (build/logs/r13_leak.out, r13_leak2.out) found that entering each interior was only a first-time upload (second visits +0g/+0t for all 21 rooms) while street events added about 10 textures each: every event actor is a SkeletonUtils clone with its own skeleton, and removing the actor never freed the skeleton bone texture (nor the tinted shirt material). A dispose() on the character controller now frees both, and rmActor calls it. After the fix six repeated street events add 0-3 textures each and 0-1 geometries (was about 10 textures per event); log r13_leakfix.out.  
   Proof: build/logs/r13_leak.out, r13_leak2.out, r13_leakfix.out
8. **Bayview Garage door opened the showroom desk** - The garage door and the Bayview Motors desk are 2.25 m apart. The prompt showed "Press E: Buy Bayview Garage" but E opened the showroom, because the prompt checked spots first and E checked the desk first. Both now pick the nearer one: at the desk the prompt and E use the desk; at the garage door they use the garage (buy $1,500, store and take out a car with E).  
   Proof: build/logs/r13_garage.out, r13_selftest_fix2.out

### Self-test checklist (one scripted pass at Low tier)

| System | What was done | Result | Log |
|---|---|---|---|
| driving | Sat in a GT, W 6 frames (3.4 m/s), steered left (steer -0.4), drove 6.1 m, F exit | PASS | `build/logs/r13_selftest.out` |
| boats | Boarded the jetmax at the marina, W throttle, 4.21 m/s on the water | PASS | `build/logs/r13_selftest.out` |
| flying: helicopter | Boarded the helicopter, Space climbed to alt 5.5 m, C descended to 3.9 m, F exit | PASS | `build/logs/r13_selftest.out` |
| flying: plane | Boarded the plane at (42,-492), warped to the Docks runway (430,-196) heading east, W for 33 frames to 26.1 m/s, Space 3 frames -> alt 8.1 m, C down to 0 m, F exit | PASS after test fix (runway heading) | `build/logs/r13_selftest_fix2.out` |
| bike lean | PCJ-600 at 57 km/h: lean -0.602 rad | PASS | `build/logs/r13_selftest.out` |
| collectibles | Token 0->1, package 0->1, secret 0->1 | PASS | `build/logs/r13_selftest.out` |
| stunt jump | 12 ramps; Dockside Way ramp cleared -> stunts 0->1, +$250 | PASS | `build/logs/r13_selftest_fix.out` |
| shops and tills | Walked into Palm & Thread with the shop interior, 8 items in the counter panel, clicked Dockers Tee: money 1000->960, till 420->430 | PASS | `build/logs/r13_selftest_fix2.out` |
| robberies and fines | Robbery: aimed at the clerk, bag filled, alarm, win 0->1, payout $560. Arrest fine: $350 (250 + 1 star x 100), money 2000->1650, stars 0 | PASS | `build/logs/r13_selftest.out` |
| gangs and turf | Kings hostile, actors 5->9, alerts 1 | PASS | `build/logs/r13_selftest.out` |
| street events | Race marker: prompt "Accept the street race", E -> phase offer -> race, money -$100 stake; endEvent -> inactive; next event spawns on the timer | PASS after test fix | `build/logs/r13_selftest_fix.out` |
| wanted stars 0 to 5 | Set 0..5, stars and police response follow each level | PASS | `build/logs/r13_selftest.out` |
| roadblocks | At wanted level: police 3->5 including 4 roadblock units | PASS | `build/logs/r13_selftest.out` |
| police chopper | Chopper shown and visible at (17.4, 33, 62.1) | PASS | `build/logs/r13_selftest.out` |
| spikes | planSpikeAhead true on the escape route | PASS | `build/logs/r13_selftest.out` |
| on-foot officers and arrest | 2 foot officers; phases idle > cuff > cuff+cuffs > walk+cuffs > load+cuffs > idle; fine $350; stars 0 | PASS | `build/logs/r13_selftest.out` |
| garages | At the desk: showroom panel 44 items. At the door: E bought Bayview Garage ($1,500, 5000->3500), expansion +3 slots, drove in and E stored the car (0->1), E on foot took it out (1->0, "waiting outside") | PASS after the desk-overlap fix | `build/logs/r13_garage.out` |
| tuning | Bayside Tuning counter: 4 items, bought engine stage 1 -> carTune true, upgrades engine 1, money 5000->3800 | PASS | `build/logs/r13_selftest_fix.out` |
| safehouses | Slept at apartment -> owned apt, loft, palm | PASS | `build/logs/r13_selftest.out` |
| phone apps | All 6 phone tabs opened with text | PASS | `build/logs/r13_selftest.out` |
| story chapters | Chapters 0-7 started and completed (First Drop, Repo Run, Too Hot, Dock Run, Skyline, Skip Trace, Sweep the Tail, Crown Courier); chapter 8 (The Crown Job) opens the heist board | PASS | `build/logs/r13_selftest_fix.out` |
| finale ending 1 | Hand the ledger to Brennan: +$12,000, "ENDING - PAID OFF - $12,000" | PASS | `build/logs/r13_selftest.out` |
| finale ending 2 | Keep the ledger: +$22,000 | PASS | `build/logs/r13_selftest.out` |
| saves and reload | Money 4321, bank 777 survived location.reload() | PASS | `build/logs/r13_selftest.out` |
| graphics menu | Medium 371 calls -> Low 249 calls at (8.4, 70) | PASS | `build/logs/r13_selftest.out` |
| audio sliders | Master 0.8->0.35, music 0.7->0.2, restored | PASS | `build/logs/r13_selftest.out` |
| weather states | clear, cloudy, overcast, rain 0.85, storm 1 | PASS | `build/logs/r13_selftest.out` |
| settings: remap, sensitivity, invert, display | Pause menu Settings & controls: 21 key buttons, 1 range, 4 selects (invert, draw distance, shadows, resolution scale), controller box; rebind forward I, reset keys; sensitivity 2.4, invert on | PASS (after F2/photo + test fixes) | `build/logs/r13_selftest_fix.out` |
| gamepad + controller prompt | Test pad connected: prompt icon shown "CONTROLLER A Jump, B Melee, X Reload, Y Vehicle, LB Use, RB Sprint, RT Fire"; stick right x=0.9, RT 1.0 -> state lx 0.88, rx 0.76, ry 0.63; disconnected -> icon hidden | PASS | `build/logs/r13_selftest_fix.out` |
| photo mode | F2 from gameplay: bar shown, HUD opacity 0, free look yaw 0->-0.6, pitch up, zoom fov 62->68, tilt roll 0.95, filter Noir, saved ViceHarbor-photo-1.png (975,804 B, 1280x720), F2 exits | PASS after F2 fix | `build/logs/r13_selftest_fix2.out` |

The pass ran in three scenario files because several checks had test-script mistakes first (wrong selector, wrong argument order, a test that pressed E for one frame at 1.6 fps): `build/research/sc_r13_selftest.cjs` (30 checks: 21 pass, 9 fail - 1 real bug, the F2 photo key, the rest test mistakes), `sc_r13_selftest_fix.cjs` (10: 6 pass, 4 fail - 1 real bug found: the Bayview Garage door opened the showroom desk), `sc_r13_selftest_fix2.cjs` (4: 3 pass; garages failed on a test expectation), `sc_r13_garage.cjs` (garage flow re-checked after the overlap fix). Logs: `build/logs/r13_selftest*.out`, `r13_garage.out`. Console errors in all test runs: 0. `shots/r13_selftest_rain.png` shows the rain state; `shots/r13_selftest_photo.png` shows photo mode with the Noir filter and tilt.

### Settings and controls (pause menu -> Settings & controls)

- **Camera & mouse:** mouse sensitivity slider 0.2-3.0 (x0.20 to x3.00), invert look (Y axis) off/on.
- **Display:** draw distance (Auto, Near, Normal, Far), shadows (Auto, Off, Low, Medium, High), resolution scale (Auto, 50%, 62%, 75%, 88%, 100%). The same values as the graphics menu; changing one updates the other.
- **Key bindings:** 21 actions, each remapped by clicking its button and pressing a key: move forward/back/left/right, sprint, jump/climb, crouch/descend, enter/exit vehicle, interact, reload/radio, melee, block, shove, horn, change camera, map legend, phone, change look, car parts (door/bonnet), weapon wheel (hold Tab), photo mode (F2). **Reset keys to defaults** button. Bindings are saved (`vice_r13_v1` in local storage) and every input path (walking, driving, menus, photo mode) reads the logical action.
- **Controller section:** shows the connected pad name and live stick/trigger values, or "No controller detected".
- **Gamepad support (driving and on foot):** left stick move / steer, right stick look, left/right triggers brake/throttle (RT fire on foot, LT aim), A jump/enter vehicle, B melee/exit, X reload, Y vehicle camera/use, LB interact, RB sprint, D-pad down/up zoom in photo mode. A small controller icon prompt (`#vhPad`) shows the pad's main buttons and hides when the pad is disconnected. Pads are read with the browser Gamepad API; a pad that the OS reports as connected works without setup.

### Photo mode (F2)

- **F2** enters and leaves photo mode from normal play (the key can be remapped in Settings).
- **Free camera:** WASD moves on the ground plane, the mouse looks around, Space/C move up and down, Z/X tilt (roll), the wheel zooms (FOV 18-85, 3 degrees per step).
- **Hide UI:** the HUD and prompt are hidden, `body.photo-on` is set, the photo bar shows the keys.
- **Filters (F):** None, Noir, Sepia, Vivid, Cool, Warm, Mono.
- **Save (Enter):** writes `Documents\ViceHarbor-photo-N.png` (1280x720, full resolution, CSS filter baked in through the canvas) and shows "Saved to Documents" with the path. On the web build it downloads the file instead.

### Stability run

One session of `build/research/sc_r13_long.cjs` at the Low tier: 16.3 minutes of scripted play after warm-up (28 cycles at about 1.6 fps, software GL, 1280x720). Each cycle walks and drives, enters an interior and leaves, changes the weather and time, starts and ends a street event, opens the phone, saves a photo every third cycle, and runs a police chase every fourth cycle. Results: JS heap 244.8 MB at start, 231.2 MB at end (peak 244.8 MB); process total (with GPU buffers) 312.9 MB at start, 251.2 MB at end; 0 console errors and 0 exceptions in the whole session (52 console messages, all info logs). GPU resource counters rose during the run (geometries 302 -> 975, textures 781 -> 1606): attribution with `sc_r13_leak.cjs` / `sc_r13_leak2.cjs` showed most of this is one-time upload of rooms and city blocks seen for the first time (all 21 interiors add +0g/+0t on a second visit), and one real leak: street event actors did not free their skeleton bone textures (about 10 textures per event). Fixed (see bugs, item 7); `sc_r13_leakfix.cjs` shows 0-3 textures per repeated event after the fix. Per-minute samples: `build/logs/r13_long.out`, summary line `LONG SUMMARY`.

### Performance (benchmark route, packaged payload)

- **low** outside (budget: worst stop under 250 draw calls): route average 209; worst stop 244 (Docks yard); max single frame 318. Interiors (budget: worst under 100 at Low): 20 rooms, worst 75 (Int. Club Neon), average 55.
- **medium** outside (budget: worst stop under 450 draw calls): route average 292; worst stop 362 (Harbor row); max single frame 501. Interiors (budget: worst under 100 at Low): 20 rooms, worst 89 (Int. Club Neon), average 69.
- **high** outside (budget: worst stop under 620 draw calls): route average 337; worst stop 402 (Vice Beach promenade); max single frame 504. Interiors (budget: worst under 100 at Low): 20 rooms, worst 93 (Int. Club Neon), average 73.
- **ultra** outside (budget: worst stop under 1,100 draw calls): route average 415; worst stop 509 (Harbor row); max single frame 624. Interiors (budget: worst under 100 at Low): 20 rooms, worst 93 (Int. Club Neon), average 73.

#### Outside stops

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under budget |
|---|---|--:|--:|--:|---|
| low | Downtown street | 232 | 318 | 394,068 | yes (under 250) |
| low | Central junction | 204 | 296 | 324,860 | yes (under 250) |
| low | Harbor row | 214 | 291 | 330,180 | yes (under 250) |
| low | Vice Beach promenade | 145 | 195 | 292,673 | yes (under 250) |
| low | Harbor Bridge | 217 | 272 | 410,456 | yes (under 250) |
| low | Docks yard | 244 | 311 | 359,677 | yes (under 250) |
| medium | Downtown street | 351 | 464 | 412,411 | yes (under 450) |
| medium | Central junction | 269 | 375 | 440,988 | yes (under 450) |
| medium | Harbor row | 362 | 501 | 535,249 | yes (under 450) |
| medium | Vice Beach promenade | 218 | 303 | 423,985 | yes (under 450) |
| medium | Harbor Bridge | 249 | 320 | 478,385 | yes (under 450) |
| medium | Docks yard | 304 | 400 | 433,708 | yes (under 450) |
| high | Downtown street | 325 | 397 | 558,543 | yes (under 620) |
| high | Central junction | 290 | 371 | 629,222 | yes (under 620) |
| high | Harbor row | 311 | 385 | 646,930 | yes (under 620) |
| high | Vice Beach promenade | 402 | 504 | 733,985 | yes (under 620) |
| high | Harbor Bridge | 311 | 382 | 672,238 | yes (under 620) |
| high | Docks yard | 381 | 462 | 622,433 | yes (under 620) |
| ultra | Downtown street | 382 | 451 | 811,596 | yes (under 1100) |
| ultra | Central junction | 341 | 411 | 822,030 | yes (under 1100) |
| ultra | Harbor row | 509 | 624 | 1,017,714 | yes (under 1100) |
| ultra | Vice Beach promenade | 440 | 527 | 820,150 | yes (under 1100) |
| ultra | Harbor Bridge | 359 | 420 | 905,944 | yes (under 1100) |
| ultra | Docks yard | 458 | 544 | 750,453 | yes (under 1100) |

#### Interiors (20 rooms, draw calls)

| Interior | Low | Medium | High | Ultra | Budget |
|---|---:|--:|--:|--:|---|
| Int. Apartment 4B | 55 | 69 | 73 | 73 | under 100 at Low |
| Int. Harbor Arms | 46 | 60 | 64 | 64 | under 100 at Low |
| Int. Threads | 42 | 56 | 60 | 60 | under 100 at Low |
| Int. Club Neon | 75 | 89 | 93 | 93 | under 100 at Low |
| Int. Harbor Bank | 50 | 64 | 68 | 68 | under 100 at Low |
| Int. Pier 9 Marine | 59 | 73 | 77 | 77 | under 100 at Low |
| Int. Quay Diner | 47 | 61 | 65 | 65 | under 100 at Low |
| Int. Rusty Anchor | 75 | 89 | 93 | 93 | under 100 at Low |
| Int. Quayside Garage | 55 | 69 | 73 | 73 | under 100 at Low |
| Int. Warehouse Office | 59 | 73 | 77 | 77 | under 100 at Low |
| Int. Harbor Lofts 2B | 70 | 84 | 88 | 88 | under 100 at Low |
| Int. Palm & Thread | 52 | 66 | 70 | 70 | under 100 at Low |
| Int. Clipper & Co | 53 | 67 | 71 | 71 | under 100 at Low |
| Int. Quick-Stop 24/7 | 53 | 67 | 71 | 71 | under 100 at Low |
| Int. Harbor Spirits | 50 | 64 | 68 | 68 | under 100 at Low |
| Int. Buoy Burgers | 54 | 68 | 72 | 72 | under 100 at Low |
| Int. Bay Pawn & Loan | 50 | 64 | 68 | 68 | under 100 at Low |
| Int. Tidewater Fuel | 50 | 64 | 68 | 68 | under 100 at Low |
| Int. Kings Corner | 51 | 65 | 69 | 69 | under 100 at Low |
| Int. Vipers Wine | 51 | 65 | 69 | 69 | under 100 at Low |

### Frame rate in this VM

There is no GPU in the build VM (software GL, 4 cores). The game runs at about 1.2-2.5 fps here, and the Update 13 video was captured at 1.51 fps of real time (504.4 s, 1280x720). Those are the measured numbers. No frame-rate claim is made for a Windows PC with a GPU.

### Limits and what was only code-checked

- Every gameplay check ran at the Low tier only. The High-tier numbers come from the benchmark route only; the High-tier story playthrough was not run.
- The Windows exe was not run on Windows: the VM has no Windows and no Wine. The packaged payload was checked file by file and run with Linux Electron.
- Gamepad input was tested with an injected pad state (the VM has no physical controller): the connected prompt, stick/trigger mapping and state readout were verified; a real pad was not held in a hand.
- Photo mode, the settings screen and the controller prompt were opened and read in screenshots. Audio was not listened to; no audio code changed.

## Earlier (Update 13, v2.2.0) - "A New Day on the Coast"

Face kit, hands, coats and skirts, smoother movement, dialogue cameras, title card/splash, new water and sky, merged interiors, gameplay video (`shots/shot13-gameplay.mp4`).

## Earlier (Update 12, v2.1.0) - "Living City"

Nine shops you can walk into, robberies with an alarm and a bag, two gangs with turf, hideouts, stash houses and enforcers, and six random street events.

## Earlier (Update 11, v2.0.0) - "Arsenal"

A real weapon roster with a weapon wheel (hold Tab), Harbor Arms gun shop, 44-vehicle garage with the Bayview Motors showroom, grenades, bat, bike lean and fall, true screen-space reflections on shop glass and car paint.

SHA-256 of the zip: `ba0b8950716517906d7cd063e276ecf5fcd4df2dd017f765e4069873dfad1081`
