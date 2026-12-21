# Update 14 (v2.3.0) - evidence

Date: 2026-12-21. Build VM: 4 cores, no GPU (software GL), Linux Electron payload. **All gameplay checks in this round ran at the Low tier only.**

## 1. Proof screenshots (opened and read)

| Shot | Shows | Seen |
|---|---|---|
| shots/r13_before_apt.png | Before: hero stuck at the Apartment 4B door behind the chair collider (pz 1.48, repeated frames) | read |
| shots/r13_after_apt.png | After: hero at the apartment door ring with the prompt "Press E: Leave apartment" | read |
| shots/r13_before_coat_back.png | Before: flat brown coat slab (cape-like) seen from behind | read |
| shots/r13_after_coat_back.png | After: wrap-around coat shell with collar and back seam behind | read |
| shots/r13_before_coat_side.png / r13_after_coat_side.png | Coat from the side before / after | read |
| shots/r13_before_coat_front.png / r13_after_coat_front.png | Coat from the front before / after | read |
| shots/r13_before_pose.png / r13_after_pose.png | Crouch pose before (one-frame snap) / after (eased) | read |
| shots/r13_before_turn.png / r13_after_turn.png | Hard turn before (0.78 rad in one frame) / after (capped turn rate) | read |
| shots/r13_settings.png | Pause menu Settings & controls: sensitivity, invert, display selects, 21 key buttons, controller box | read |
| shots/r13_pad_prompt.png | Small controller prompt while a pad is connected | read |
| shots/r13_photo_noir.png | Photo mode with the Noir filter (early smoke test) | read |
| shots/r13_selftest_photo.png | Photo mode from the self-test: bar with keys, HUD hidden, camera tilted (roll 0.95), Noir filter, FOV zoomed | read |
| shots/r13_photo_saved.png | The PNG saved by Enter in photo mode into Documents (1280x720, 975,804 B), same frame | read |
| shots/r13_selftest_rain.png | Weather state rain during the self-test | read |

## 2. Bugs fixed (before / after)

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

## 3. Self-test checklist (printed logs)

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

- Final tally: 30 checks, all pass after the fixes. Part 1 (`r13_selftest.out`): 30 checks, 21 pass, 9 fail (1 real bug: F2 photo key; 8 test-script mistakes: plane without runway heading, wrong `.stunts` field, wrong shop selector, `endEvent` immediate respawn, `buyGarage` debug = expansion, chapter cutscene blocking the next start, multi-statement eval, hints field is a string). Part 2 (`r13_selftest_fix.out`): 10 checks, 6 pass, 4 fail (1 real bug found: Bayview Garage door opened the showroom desk; 3 test-script). Part 3 (`r13_selftest_fix2.out`): 4 checks, 3 pass (garages: test expectation). Garage flow re-run after the overlap fix: `r13_garage.out` (garage bought $1,500, slot +3, store 0->1, take out 1->0). Console errors / exceptions in all runs: 0.
- Console tally: `events: console=91 errors=0 exceptions=0` (part 1), `errors=0 exceptions=0` (part 2), `errs []` (part 3 and garage).

## 4. Walk audit of doors, lifts, stairs and interior exits

- `build/logs/r13_interiors.out`: 20 of 20 interiors walked to the Leave hotspot with real W and left with E (apartment trace 0.1, 3.17 -> outside 5.9, 20).
- `build/logs/r13_doors9.out` and `r13_door2.out`: 9 shop doors. With a 140 ms E tap 7 of 9 passed; the 2 misses were the 1.6 fps frame clamp. With E held across one frame (the way the game reads a key press at this frame rate) all tested doors entered walking, reached Leave, exited with E and stayed outside (interior null for 4 frames).
- Lift and stair colliders were not a separate bug; all interior hotspots are reachable on foot (see the 20 of 20 walk trace).

## 5. Stability run (`build/research/sc_r13_long.cjs`, log `build/logs/r13_long.out`)

- 16.3 minutes of scripted play after warm-up, 28 cycles at about 1.6 fps (software GL, 1280x720).
- JS heap 244.8 MB at start -> 231.2 MB at end, peak 244.8 MB. Process total 312.9 MB -> 251.2 MB (including GPU buffers).
- Console errors 0, exceptions 0 (52 console messages, all info logs).
- GPU counters rose: geometries 302 -> 975, textures 781 -> 1606. Attribution (`build/logs/r13_leak.out`, `r13_leak2.out`): entering and leaving all 21 interiors a second time adds +0g/+0t per room (first visit is a one-time upload); teleport, phone, settings panel, bringCar: 0; weather ~+1.5 tex per change; street events ~+10 tex per event (real leak: skeleton bone texture and tinted shirt material of each event actor not freed in rmActor). Police chase +~17 geoms per call (cop cars despawn 4 s later; they are clones that share the template geometry).
- Leak fixed: `instantiateCharacter` now gives the controller a `dispose()` that frees the cloned skeleton bone textures and the tinted shirt material, and `rmActor` calls it. Check (`build/logs/r13_leakfix.out`): after the first-use upload, six repeated mugging events added +1g/+3t in total and six race/alarm events +4g/+4t (before the fix: +82 textures over 8 mixed events). JS heap 214.9 -> 221.9 MB in the check.

## 6. Benchmark (`--benchmark`, packaged Linux payload, fresh profile)

- JSON: `build/research/r13_bench_final.json` (from `build/bench-cli-home/Documents/ViceHarbor-benchmark.json`), log `build/logs/bench_r13.out`, version 2.3.0, 2026-12-21T02:21:48.760Z.
- Budget: outside stops - Low < 250, Medium < 450, High < 620, Ultra < 1100 draw calls; interiors - every room < 100 draw calls at Low.

### Outside stops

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

- **low** outside (budget: worst stop under 250 draw calls): route average 209; worst stop 244 (Docks yard); max single frame 318. Interiors (budget: worst under 100 at Low): 20 rooms, worst 75 (Int. Club Neon), average 55.
- **medium** outside (budget: worst stop under 450 draw calls): route average 292; worst stop 362 (Harbor row); max single frame 501. Interiors (budget: worst under 100 at Low): 20 rooms, worst 89 (Int. Club Neon), average 69.
- **high** outside (budget: worst stop under 620 draw calls): route average 337; worst stop 402 (Vice Beach promenade); max single frame 504. Interiors (budget: worst under 100 at Low): 20 rooms, worst 93 (Int. Club Neon), average 73.
- **ultra** outside (budget: worst stop under 1,100 draw calls): route average 415; worst stop 509 (Harbor row); max single frame 624. Interiors (budget: worst under 100 at Low): 20 rooms, worst 93 (Int. Club Neon), average 73.

### Interiors (20 rooms)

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

## 7. Checked in code and logs only, or not done

- High-tier playthrough: not run this round.
- Windows exe: not run on Windows (no Windows, no Wine). The payload was inspected file by file and run with Linux Electron.
- Frame rate: the game runs at about 1.6 fps in this VM (software GL, no GPU). The Update 13 video was captured at 1.51 fps of real time. That is the frame rate here; no claim is made for a PC with a GPU.
- Gamepad: tested with an injected pad state; no physical controller was available in the VM.
- Audio: not listened to; no audio code changed.
