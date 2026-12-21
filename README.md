# Vice Harbor - Windows Desktop App

Update 13 (v2.2.0), "A New Day on the Coast", is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Gameplay video (low tier, one take, 504.4 s, 1280x720):** https://vice-harbor-75dm0r.freebuff.site/shot13-gameplay.mp4 (also in this repo: `shots/shot13-gameplay.mp4`)
- **Direct zip (218,623,255 bytes / 208.5 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **SHA-256 of the zip:** `09d831dd97fe443e9b5f620b492bf2286f0ea00fbc85700e5108186bff9fcbbf`
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v2.2.0

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: `ViceHarbor.exe --debug` keeps the performance readout (fps, ms, draw calls, triangles, quality tier) on. It can also be switched on in the pause menu (Esc) under Performance overlay.
5. Optional: `ViceHarbor.exe --benchmark` runs the fixed benchmark route (six outside stops plus 20 interiors at low, medium, high and ultra) and saves `ViceHarbor-benchmark.json` to your Documents folder.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 13 (v2.2.0) - "A New Day on the Coast"

No new districts and no new story chapters. This update is about how the game looks, moves and sounds on screen, plus the interior draw-call budget.

### Gameplay video

`shots/shot13-gameplay.mp4` is one continuous take at the Low tier with real keyboard and mouse input, captured with the game window grabber (504.4 s, 1280x720, 761 pushed frames, median frame gap 814 ms). It shows: the title card; the sidewalk outside Apartment 4B just north of the crosswalk; walking to the car and getting in (F); driving north in the right lane; a 3-star police chase; the roadblock ahead on the road with two cruisers across it; getting out (F); the weapon wheel (hold Tab) with the Stinger SMG chosen with 2; aiming with the right mouse button and firing with the left; a reload (R); more fire; driving on to Tidewater Fuel; walking in through the door with W; aiming at the clerk and left-clicking; the alarm and the bag ($700); walking out; driving back south; walking to Marta; and the three opening lines of the Quiet Money chapter in the new camera shots - over the shoulder, two-shot, and the dolly push-in with the player's jaw moving on the YOU line. Debug helpers used for the take: the SMG was added to the inventory; the wanted level was set to 3 for the chase and cleared after the shoot-out; the camera yaw was set; the start position and the car were placed; the car was moved once to the kerb by the shop door (bringCar), turned round with warpCar after a short 3-point turn with keys, and warped 26 m past the roadblock when it was stuck (warpCar); health was reset during the shoot-out; the three dialogue lines were started with r8.say() instead of the phone call.

### Hands, faces and cloth

- **Face kit:** the player and the five named speakers get a nose (bridge, tip, nostrils), ears, hooded upper eyelids with lower lid rims, and a mouth rig: dark cavity, upper and lower teeth, lips, and a chin/jaw group that rotates open. Other pedestrians get the nose, ears and lips merged into their body mesh (no extra draw call).
- **Blink and talk:** the player blinks every 2-5 s (eyelids close about 0.5 rad and open again). While a dialogue line spoken by YOU is on screen, the jaw opens and closes with the syllable rhythm of the line.
- **Hands:** the player gets a palm, four fingers of three segments each, and a thumb on each hand. They sit on the Hand_L and Hand_R bones and are visible in the aim pose (both hands forward on the weapon).
- **Coats and skirts:** the player wears a tan coat (back panel, two front panels, lapels) on the chest bone. Male pedestrians and speakers wear coats, women wear pleated skirts that flare from the waist to the hem. A vertex shader waves the hem with time and a wind value (calm 0.28, gusts up to 0.60, more in rain). Coats and skirts show within 15 m of the camera and are hidden indoors to save draw calls.
- **Smoother movement:** walk and run clips blend by speed (with stride), the body turns toward the move direction at a capped rate instead of snapping, crouch height eases, and pose bones (aim, umbrella, phone, flinch) ease back into the locomotion clip when released.

### Dialogue cameras, title card, splash

- Each dialogue line uses one of three cameras in turn: over the shoulder of the listener toward the speaker, a two-shot from the side, or a slow dolly that pushes in from 3.05 m to 1.60 m. The player turns to the speaker and the nearest speaker turns to the player.
- A title card ("VICE HARBOR / UPDATE 13 / A NEW DAY ON THE COAST") shows for 2.65 s the first time you press Click to play.
- A loading splash covers the first load and fades out when the world is ready.

### Water and sky

- **Waves:** the bay and the sea use a 1400 x 1700 m grid with four crossing swell trains (wavelengths 0.085, 0.060, 0.030, 0.014 in wave units). The slope of the swell tilts the shading normal, so the light moves across the wave faces. The marina basin stays calmer.
- **Foam and wakes:** foam is stronger along shores and quays. Up to eight hulls leave a wake: two V arms, a churned trail and bow foam. The player's boat is forced into wake slot 0 so it always has a wake.
- **Sun glint:** a tight sparkle plus a broad sheen where the sun reflects off the water.
- **Sky:** sunrise (peach/pink horizon) and sunset (amber/violet horizon) use separate colour ramps. At night, two layers of stars twinkle above a faint milky band.

### Interiors and performance

- **Interior merge:** every interior room merges its static direct-child meshes by material into one mesh per material. The benchmark now enters 20 rooms (11 base rooms plus the 9 shop interiors of Update 12) at every tier and records draw calls, triangles and frame time for each.
- **Result:** interior worst case 75 draw calls at Low and 93 at High (the same rooms measured 133-229 before this update). Every interior is under the 200-call budget on every tier.
- **Outside:** Low tier worst stop 246 draw calls (Docks yard; target under 250), High tier worst stop 402 (Vice Beach promenade; target under 620).
- **Low-tier LOD changes made for this budget:** roof, roof-detail and roof-tank chunks are merged into one mesh per material; rigged pedestrians switch to their one-call impostor beyond 15 m (was 22 m); coats and skirts show within 15 m; far-side named residents show within 12 m (was 20 m); dock workers show within 14 m (was 24 m).

### Measured frame cost (benchmark route)

Measured in the build VM with the packaged app and `--benchmark` (software GL, 1280x720, 6 frames per stop, fresh profile). Frame rates in this VM are 0.4-2.5 fps because there is no GPU; draw calls and triangles are the numbers that matter here.

#### Outside stops

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under budget |
|---|---|--:|--:|--:|---|
| low | Downtown street | 221 | 305 | 318,544 | yes (under 250) |
| low | Central junction | 201 | 295 | 320,970 | yes (under 250) |
| low | Harbor row | 220 | 300 | 451,713 | yes (under 250) |
| low | Vice Beach promenade | 145 | 195 | 293,223 | yes (under 250) |
| low | Harbor Bridge | 223 | 278 | 478,515 | yes (under 250) |
| low | Docks yard | 246 | 311 | 360,155 | yes (under 250) |
| medium | Downtown street | 343 | 451 | 550,638 | yes (under 450) |
| medium | Central junction | 290 | 409 | 573,498 | yes (under 450) |
| medium | Harbor row | 352 | 476 | 632,734 | yes (under 450) |
| medium | Vice Beach promenade | 218 | 303 | 424,535 | yes (under 450) |
| medium | Harbor Bridge | 262 | 343 | 502,669 | yes (under 450) |
| medium | Docks yard | 310 | 409 | 434,262 | yes (under 450) |
| high | Downtown street | 334 | 412 | 686,216 | yes (under 620) |
| high | Central junction | 319 | 408 | 786,647 | yes (under 620) |
| high | Harbor row | 293 | 362 | 619,180 | yes (under 620) |
| high | Vice Beach promenade | 402 | 504 | 735,226 | yes (under 620) |
| high | Harbor Bridge | 317 | 390 | 714,166 | yes (under 620) |
| high | Docks yard | 398 | 482 | 644,224 | yes (under 620) |
| ultra | Downtown street | 430 | 516 | 1,019,675 | yes (under 1100) |
| ultra | Central junction | 389 | 474 | 1,064,711 | yes (under 1100) |
| ultra | Harbor row | 400 | 478 | 1,001,330 | yes (under 1100) |
| ultra | Vice Beach promenade | 440 | 527 | 821,490 | yes (under 1100) |
| ultra | Harbor Bridge | 332 | 408 | 732,018 | yes (under 1100) |
| ultra | Docks yard | 498 | 593 | 810,329 | yes (under 1100) |

- **low** outside (budget: worst stop under 250 draw calls): route average 209; worst stop 246 (Docks yard); max single frame 311. Interiors (budget: worst under 200): 20 rooms, worst 75 (Int. Club Neon), average 55, max single frame 75.
- **medium** outside (budget: worst stop under 450 draw calls): route average 296; worst stop 352 (Harbor row); max single frame 476. Interiors (budget: worst under 200): 20 rooms, worst 89 (Int. Club Neon), average 69, max single frame 89.
- **high** outside (budget: worst stop under 620 draw calls): route average 344; worst stop 402 (Vice Beach promenade); max single frame 504. Interiors (budget: worst under 200): 20 rooms, worst 93 (Int. Club Neon), average 73, max single frame 93.
- **ultra** outside (budget: worst stop under 1,100 draw calls): route average 415; worst stop 498 (Docks yard); max single frame 593. Interiors (budget: worst under 200): 20 rooms, worst 93 (Int. Club Neon), average 73, max single frame 93.

#### Interiors (20 rooms, draw calls)

| Interior | Low | Medium | High | Ultra | Budget |
|---|---:|--:|--:|--:|---|
| Int. Apartment 4B | 55 | 69 | 73 | 73 | under 200 |
| Int. Harbor Arms | 46 | 60 | 64 | 64 | under 200 |
| Int. Threads | 42 | 56 | 60 | 60 | under 200 |
| Int. Club Neon | 75 | 89 | 93 | 93 | under 200 |
| Int. Harbor Bank | 50 | 64 | 68 | 68 | under 200 |
| Int. Pier 9 Marine | 59 | 73 | 77 | 77 | under 200 |
| Int. Quay Diner | 47 | 61 | 65 | 65 | under 200 |
| Int. Rusty Anchor | 75 | 89 | 93 | 93 | under 200 |
| Int. Quayside Garage | 55 | 69 | 73 | 73 | under 200 |
| Int. Warehouse Office | 59 | 73 | 77 | 77 | under 200 |
| Int. Harbor Lofts 2B | 70 | 84 | 88 | 88 | under 200 |
| Int. Palm & Thread | 52 | 66 | 70 | 70 | under 200 |
| Int. Clipper & Co | 53 | 67 | 71 | 71 | under 200 |
| Int. Quick-Stop 24/7 | 53 | 67 | 71 | 71 | under 200 |
| Int. Harbor Spirits | 50 | 64 | 68 | 68 | under 200 |
| Int. Buoy Burgers | 54 | 68 | 72 | 72 | under 200 |
| Int. Bay Pawn & Loan | 50 | 64 | 68 | 68 | under 200 |
| Int. Tidewater Fuel | 50 | 64 | 68 | 68 | under 200 |
| Int. Kings Corner | 51 | 65 | 69 | 69 | under 200 |
| Int. Vipers Wine | 51 | 65 | 69 | 69 | under 200 |

### Limits and what is only code-checked

- Everything in this update was tested at the Low tier only. The High-tier story playthrough was not run in this round.
- The Windows exe was not run on Windows: the build machine has no Windows and no Wine. The packaged payload was checked file by file and run with Linux Electron instead.
- The video is a real game run, but at 1-2 fps in the VM: the capture is variable-frame-rate and shows about 1.51 frames per second of real time.
- Cloth sway, the dolly camera and the loading splash were checked in screenshots and code. Nobody watched them in real-time motion on a GPU.
- Nobody listened to the audio in this round; no audio code changed.

## Earlier (Update 12, v2.1.0) - "Living City"

Nine shops you can walk into (clothes, barber, 24/7, liquor, fast food, pawn shop, garage forecourt, two gang stores), robberies with an alarm and a bag, two gangs with turf, hideouts, stash houses and enforcers, and six random street events.

## Earlier (Update 11, v2.0.0) - "Arsenal"

A real weapon roster with a weapon wheel (hold Tab), Harbor Arms gun shop, 44-vehicle garage with the Bayview Motors showroom, grenades, bat, bike lean and fall, true screen-space reflections on shop glass and car paint.

## Earlier (Update 10, v1.9.0) - "Feel and Realism"

Hit reactions by body part, ragdolls with flopping limbs, a get-up after non-lethal knock-downs, officers taking cover and dodging, a three-hit melee combo with block and shove, weapon recoil, muzzle flash, shell casings, bullet holes, and car panel damage.

SHA-256 of the zip: `09d831dd97fe443e9b5f620b492bf2286f0ea00fbc85700e5108186bff9fcbbf`
