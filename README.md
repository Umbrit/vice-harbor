# Vice Harbor - Windows Desktop App

Update 12 (v2.1.0), "Living City", is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (218,604,658 bytes / 208.5 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v2.1.0

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: `ViceHarbor.exe --debug` keeps the performance readout (fps, ms, draw calls, triangles, quality tier) on. It can also be switched on in the pause menu (Esc) under Performance overlay.
5. Optional: `ViceHarbor.exe --benchmark` runs the fixed benchmark route (six stops - four city stops plus Harbor Bridge and Docks yard - at low, medium, high and ultra) and saves `ViceHarbor-benchmark.json` to your Documents folder.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 12 (v2.1.0) - "Living City"

No new districts and no new story chapters. This round makes the city a place you can walk into, rob, join a turf war in, and meet on the street.

### Shops you can walk into

Seven new shops plus two gang-run stores. Each has a clerk behind a counter, shelves or hangers, a till screen that shows its cash, a door sign, and an automatic door that slides open as you approach. Walk in through the door or press **E** at it; press **E** at the counter to open the shop panel and click **Buy**.

- **Palm & Thread** (clothes, 47.5, 20): 8 outfits ($40-$200). Buying an outfit changes the player model's top, trousers and shoes. Owned outfits can be put on again for free.
- **Clipper & Co** (barber, -7.5, -20): 5 haircuts ($40-$90): Clean Shave, Buzz Cut, Mohawk, Long Hair, Big Curls. Each one hides the base hair and adds a new hair mesh to the character's Head bone.
- **Quick-Stop 24/7** (-47.5, 60) and **Harbor Spirits** (-47.5, -20): snacks, drinks, first aid, liquor; every item heals a set amount.
- **Buoy Burgers** (fast food, 47.5, -60): burger, double, fries, shake, family meal; food heals.
- **Bay Pawn & Loan** (-7.5, -100): sells your stolen goods for $55 each from the pawnbroker's till.
- **Tidewater Fuel** (forecourt, 7.5, 140): repairs your showroom cars ($80) and sells coffee and a protein bar.
- **Kings Corner** (72.5, 140) and **Vipers Wine** (-72.5, -140): gang-run stores.
- Cash is used first, then the bank, like the other shops. Every purchase, till change, owned outfit and haircut is saved in `career.r11` and kept across restarts.

### Robberies

- Inside a shop, aim at the clerk and left-click. The clerk raises both arms and fills a bag on the counter.
- After 1 s the alarm rings: red beacon, 2 stars, two officers come to the shop street address.
- When the bag is full, walk out and lose the stars (leave the area). When the stars clear, you get the till cash and stolen items for the pawn shop. The till is then left at $35 and the shop is marked robbed.
- Fail: leave before the bag is full, or get cuffed. A busted robbery pays nothing, the bag is gone, and the normal fine is charged.
- Gang stores (Kings Corner, Vipers Wine) fight back: the clerk fires at you across the counter, the alarm starts at once, 1 star goes up and the whole gang goes hostile.

### Gangs and territory

- **Harbor Kings** (gold): turf blocks x 0..80, z 80..160; hideout (72.5, 100); stash house (47.5, 87.5); gold Phoenix; store Kings Corner.
- **Dockside Vipers** (green): turf blocks x -80..0, z -160..-80; hideout (-72.5, -100); stash house (-47.5, -87.5); green Stinger; store Vipers Wine.
- Each gang has three members at the hideout and two lookouts at its store. On their turf they watch you, warn you once, then go hostile after 10 s on foot (5 s in a car) or at once if you fire a gun there.
- Shoot one member: every member of that gang goes hostile and comes for you (5.6 m/s chase, fire at under 19 m).
- Stash house: press **E** to take $950-$1,500. 42 s later four enforcers leave the hideout to retake the stash; if two or more stand at the stash for 5 s while you are more than 15 m away, the gang retakes it. Kill all four and the block stays yours.
- Turf blocks are tinted on the radar and drawn on the phone MAP page with hideouts, stash houses and every shop.

### Street life

Random events spawn away from shops and hideouts while you are free on the street. Each has an E prompt and pays or costs money:

- **Mugging:** tackle the mugger; the victim pays $70-$140.
- **Broken-down car:** pay $20 for parts, fix it, the driver pays $90.
- **Street race challenge:** $100 entry, win $300 by reaching the marker before the red racer.
- **Shop alarm:** catch the thief running from a shop with a bag; the owner pays $120.
- **Bar fight outside Club Neon:** break it up for $60; you take 4 damage.
- **Lift job:** drive the waiting driver to a far address within 110 s for $180.

### Limits and what is only code-checked

- The Windows exe was not run on Windows: the build machine has no Windows and no Wine. The packaged payload was checked file by file and run with Linux Electron instead.
- Street-event spawns are off during the benchmark route so the route stays repeatable. In normal play they spawn about every 55-100 s.
- Gang members are hidden beyond 62 m (their skinned meshes skip frustum culling) to stay inside the draw-call budget.
- The full story playthrough was not repeated at High tier in this build VM; all Update 12 proofs ran at Low tier.

### Performance

- Low tier worst stop 246 draw calls (target under 250); High tier worst stop 394 draw calls (target under 620).

## Earlier (Update 11, v2.0.0) - "Arsenal"

A real weapon roster with a weapon wheel (hold Tab), Harbor Arms gun shop, 44-vehicle garage with the Bayview Motors showroom, grenades, bat, bike lean and fall, true screen-space reflections on shop glass and car paint.

## Earlier (Update 10, v1.9.0) - "Feel and Realism"

Hit reactions by body part, ragdolls with flopping limbs, a get-up after non-lethal knock-downs, officers taking cover and dodging, a three-hit melee combo with block and shove, weapon recoil, muzzle flash, shell casings, bullet holes, and car panel damage.

## Earlier (Update 9, v1.8.0) - "The Long Haul"

A three-act crime story with letterboxed, skippable cutscene dialogue, eight story chapters across the city, Harbor Bridge, Vice Docks, the marina and the airfield, a phone STORY page, and a multi-stage finale (drive, boat, plane, choice of ending).

## Measured frame cost (benchmark route)

Measured in the build VM with the packaged app and `--benchmark` (software GL, 1280x720, 6 frames per stop, fresh profile). Frame rates in this VM are 0.3-1.6 fps because there is no GPU; draw calls and triangles are the numbers that matter here.

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under target |
|---|---|--:|--:|--:|---|
| low | Downtown street | 229 | 316 | 274,045 | yes (under 250 calls) |
| low | Central junction | 232 | 330 | 365,521 | yes (under 250 calls) |
| low | Harbor row | 234 | 316 | 455,548 | yes (under 250 calls) |
| low | Vice Beach promenade | 134 | 181 | 237,999 | yes (under 250 calls) |
| low | Harbor Bridge | 220 | 286 | 403,531 | yes (under 250 calls) |
| low | Docks yard | 246 | 317 | 322,598 | yes (under 250 calls) |
| medium | Downtown street | 342 | 457 | 536,330 | yes (under 450 calls) |
| medium | Central junction | 345 | 493 | 594,653 | yes (under 450 calls) |
| medium | Harbor row | 347 | 470 | 645,697 | yes (under 450 calls) |
| medium | Vice Beach promenade | 207 | 292 | 369,636 | yes (under 450 calls) |
| medium | Harbor Bridge | 272 | 350 | 542,303 | yes (under 450 calls) |
| medium | Docks yard | 293 | 385 | 386,282 | yes (under 450 calls) |
| high | Downtown street | 321 | 398 | 742,540 | yes (under 620 calls) |
| high | Central junction | 292 | 379 | 800,317 | yes (under 620 calls) |
| high | Harbor row | 297 | 368 | 686,803 | yes (under 620 calls) |
| high | Vice Beach promenade | 394 | 497 | 684,870 | yes (under 620 calls) |
| high | Harbor Bridge | 330 | 401 | 647,316 | yes (under 620 calls) |
| high | Docks yard | 385 | 472 | 590,584 | yes (under 620 calls) |
| ultra | Downtown street | 347 | 408 | 999,479 | yes (under 1,100 calls) |
| ultra | Central junction | 441 | 535 | 1,044,622 | yes (under 1,100 calls) |
| ultra | Harbor row | 417 | 501 | 931,224 | yes (under 1,100 calls) |
| ultra | Vice Beach promenade | 432 | 520 | 782,058 | yes (under 1,100 calls) |
| ultra | Harbor Bridge | 335 | 397 | 752,511 | yes (under 1,100 calls) |
| ultra | Docks yard | 453 | 530 | 694,258 | yes (under 1,100 calls) |

- **low** (target worst stop under 250 draw calls): route average 216 calls, 343,207 triangles; highest stop 246 calls (Docks yard), max single frame 330 calls, highest triangles 455,548 - under the call target.
- **medium** (target worst stop under 450 draw calls): route average 301 calls, 512,484 triangles; highest stop 347 calls (Harbor row), max single frame 493 calls, highest triangles 645,697 - under the call target.
- **high** (target worst stop under 620 draw calls): route average 336 calls, 692,072 triangles; highest stop 394 calls (Vice Beach promenade), max single frame 497 calls, highest triangles 800,317 - under the call target.
- **ultra** (target worst stop under 1,100 draw calls): route average 404 calls, 867,359 triangles; highest stop 453 calls (Docks yard), max single frame 535 calls, highest triangles 1,044,622 - under the call target.

SHA-256 of the zip: `fb62669c8ae410238257a2e9ae72971d37d3cc425beb32119c0fcc09b635aa12`
