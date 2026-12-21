# Vice Harbor - Windows Desktop App

Update 22 (v3.1.0), "The picture and the crowd" (temporal anti-aliasing, 300 m haze, a fuller Ocean Drive with 48 new people and 7 queued cars, a reworked post chain, and the high-tier draw-call miss closed).

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (219,494,592 bytes / 209.3 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **SHA-256 of the zip:** `69f19e81c40ca45eb32abdd4eecbbe958a6592eed0980a6ea90c5aaf298c4eec`
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v3.1.0
- **Evidence file (numbered proofs + pictures in `shots/`):** shots/v26-EVIDENCE.md

## New in Update 22 (v3.1.0) - "The picture and the crowd"

- **Anti-aliasing:** a temporal pass accumulates 16 sub-pixel samples of the camera projection on the same frame, with depth reprojection, a 3x3 colour clamp, cut detection and a ping-pong half-float history; FXAA stays after it. 1:1 crops before (FXAA only) and after: `shots/r21_evidence_aa.png`; pan strip: `shots/r21_evidence_pan.png`.
- **AA numbers (1:1 crop, high-frequency edge residual on edge pixels x1000):** railings 37.13 to 42.75, palm head 38.71 to 36.86, neon tubes 47.27 to 49.60, roofline 39.56 to 39.42. Edge gradient: 158.1 to 170.2, 156.6 to 147.9, 202.3 to 206.9, 162.3 to 161.9. Slow pan edge flicker 69.41 to 66.91 raw, 53.45 to 48.27 motion-compensated (-9.7 percent). The still-frame noise fell on 2 of 4 crops only.
- **Draw distance haze:** fog density 0.00261 in clear weather (Update 21 about 0.0015): FogExp2 haze 14.2 percent at 150 m, 23.8 percent at 200 m, 45.8 percent at 300 m, 66.4 percent at 400 m. Shot: `shots/r21_far300_day.png`.
- **Crowd and traffic on Ocean Drive (high tier):** 48 new people (21 moving, 27 posed) join the 36 strip actors: walking groups, couples, zebra crossers at two crossings, joggers, bench and cafe sitters, leaners, road workers with cones, a vendor cart, a bus stop queue with a new shelter, photographers; 11 poses. 3 extra moving cars, 7 queued/double-parked cars. In the camera frustum: day 69 actors / 30 cars, sunset 69 / 30, night 67 / 30. Pictures: `shots/r21_evidence_crowd.png`.
- **Post and colour:** 4-draw light-only bloom, colour-keeping highlight shoulder 0.80, filmic S-curve 0.22, toe 0.012, saturation 1.05, vignette 0.34. Bright-pixel colour: sun 0.0714 to 0.0794, neon 0.0973 to 0.1073; white-clipped pixels 0; darkest 5 percent: sun 0.109 to 0.089, corner 0.0419 to 0.0369, neon 0.0056 to 0.0020. Pictures: `shots/r21_evidence_post.png`.
- **Budget, same probe (start view), four tiers:** fps 1.25 / 1.0 / 0.75 / 0.75. Draw calls low **327** (budget 514), medium **400** (631), high **535** (590, 55 under), ultra **545** (914); v3.0.0: 327 / 599 / 619 / 676. Triangles 503,604 / 1,004,094 / 1,348,463 / 1,403,654; single-frame check 334 / 401 / 541 / 542 calls. The budget holds at all four tiers. Full reference views on high draw 780 to 902 calls per frame (reset + one render): ref_a 857, ref_b 902, beach_day 780, crowd day 807.
- **Five reference presets re-shot, MAD vs GTA VI reference:** ref_a 80.26 to 80.38 (+0.12), ref_b 62.81 to 63.53 (+0.72); the three beach presets have no GTA VI reference. Table: `shots/r21_evidence_refs.png`.
- **Not proven:** still-frame AA noise is mixed (railings +15.1 percent, neon +4.9 percent, palm -4.8 percent, roofline -0.4 percent); the new crowd and queued cars are on high and ultra only; the strip is 152 m long so the 300 m haze is the fog curve over the far city; seated and leaning poses are static; Windows GPU frame rate was not measured (software GL only).

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional flags: `ViceHarbor.exe --report`, `--debug`, `--benchmark` (same as earlier builds).

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 20 (v2.9.0) - "Street-level fidelity"

- **Band bug on the OCEAN VIEW wall fixed:** the ghost of the far skyline on the hotel wall was not the wet-road reflections. The GTAO (ambient-occlusion) pass skipped the R18 hotel/road/paving meshes, so its buffer saw the far city through the wall. With those meshes kept in the AO buffer (`aoKeep` in `public/game.js`) the wall patch variation (std) went from 23.88 to 2.52; with the AO pass switched off for the probe it was 1.6. Same camera: `shots/r19_band_bug.jpg`.
- **People, three levels of detail:** a new close body (5,616-5,936 triangles) inside 15 m with shoulders, elbows, knees, hands, hair clumps and clothing folds, and the face kit (eyes with pupils, brows, nose, lips, ears, blush, glasses) now attaches to strip actors - it was silently skipped before. The old rig (13,372-15,020 triangles) covers 15-26 m on high and 15-30 m on ultra; flat impostors (1,580 triangles) beyond. Not 15-40 m: a 40 m rig band was over the tier budget. Six people front and back: `shots/r19_peds_sheet.jpg`; faces (2x crop of the full frame): `shots/r19_faces_sheet.jpg`.
- **Cars:** door and panel seams, chrome door handles, and wheels with rim lip, hub and five spokes: 1,876-2,116 triangles per car kit. Four close-ups: `shots/r19_cars_sheet.jpg`. Wipers, mirrors, badges, lamp lens + indicator, plates, grille slats and visible seats were built and removed because they looked wrong at this scale - they are not in this build.
- **Ground and facades on Ocean Drive:** paving slabs with colour variation and dirt joints, tar seams, manholes, worn lane paint and tyre-worn lanes; window frames with reveals, balconies with railings, AC units, fire escapes, cables, roof clutter, sign frames and brackets. Shown from a 1.6 m ground camera and from across the street, day and night: `shots/r19_facade_ground_sheet.jpg`. These layers are Update 19 content, shown again with the corrected AO.
- **Neon and night:** halo bloom on the neon tubes, a pink wash on the OCEAN VIEW wall, light pools on the pavement, wet-road streak reflections (`shots/r19_neon_night_sheet.jpg`). The road reflections are screen-space streak cards, not mirror reflections.
- **Budget, same probe (start view) before and after:** fps 1.5 / 1.0 / 0.75 / 0.75 unchanged at low / medium / high / ultra (software GL, no GPU). Draw calls: low 312 to 514, medium 1,376 to 631, high 700 to 590, ultra 1,448 to 914. Triangles: low 563,826 to 952,151, medium 2,435,493 to 1,112,863, high 1,326,311 to 1,369,866, ultra 2,920,411 to 2,386,762. Low tier grew, the other three got lighter.
- **Five reference presets re-shot at the same framing:** mean absolute pixel difference v2.9.0 vs v2.8.0: ref_a 12.22, ref_b 7.69, beach_day 7.32, beach_sunset 7.41, beach_night 3.60 (of 255). Against the GTA VI references the number did not improve (ref_a 82.83 to 83.70, ref_b 62.67 to 63.05): it mostly measures camera framing and lighting. Sheets: `shots/r19_compare_a.jpg`, `r19_compare_b.jpg`, `r19_before_after_beach.jpg`.
- **Not proven:** Windows behaviour (the zip is built and hashed but not run on Windows), real GPU 60 fps, a physical controller, sound by ear.

## New in Update 19 (v2.8.0) - "Reference match"

- **Reference match mode (debug):** six fixed presets (`ref_a`, `ref_b`, `beach_day`, `beach_sunset`, `beach_night`, `beach_guard`). A preset fixes camera position, angle, field of view, time of day, weather, graphics tier and colour grade, hides the HUD, resets the fixed actors, renders at 1280x720 and saves a PNG to Documents. Two calls of `ref_b` in one run gave the same camera, time and counts, and a mean pixel difference of 1.6 of 255 (film grain seed). Start with `ViceHarbor.exe --debug`; the API is `__game.r18.refShot('ref_b')`.
- **Ocean Drive frontage:** six art-deco hotels in a row (STARLITE, CORAL SANDS, OCEAN VIEW, DIXON, FLAMINGO, BAYSHORE) with mullioned windows, glass lobbies, teal skirting, canopy neon, a horizontal neon sign, a vertical blade sign and a rooftop sign on OCEAN VIEW; four glass condo towers behind; 24 palms; street lamps, planters, bins, benches, cafe tables, parking meters, utility poles and overhead wires; parking lanes, double yellow centre line, lane ticks and two zebra crossings.
- **Vice Beach:** four extra umbrellas, towels and six sunbathers, a lifeguard tower at (222.6, 36) with a bored guard at the rail, a volleyball net and a sea wall. Shots from one camera at day 12:30, sunset 17:21 and night 21:30 (`beach_day`, `beach_sunset`, `beach_night`).
- **People and traffic at the reference angle:** 36 fixed actors. Golden-hour preset `ref_a`: 12 strip actors, 21-26 city pedestrians and 5 cars in view. Night preset `ref_b`: 21 strip actors, 1-10 city pedestrians and 6 cars in view, including the parked police car with flashing brake lights and a red tail light pool.
- **Light and colour:** golden-hour sun ramp, cream horizon and deeper upper-sky blue, fewer stars; teal-orange film grade (a ShaderPass after output) with a "Colour grade (teal-orange film look)" On/Off row in the Graphics menu (saved on the PC, default on); at night two neon point lights (pink at OCEAN VIEW, teal at DIXON, half strength), warm lobby glow and additive wet-road neon streaks.
- **Five gaps fixed this round:** street scale and density, golden-hour light, colour grade with toggle, crowd and traffic counts at the reference angle, and materials on the nearest surfaces (pavers, asphalt, kerbs, stucco walls, mullioned glass, warm lobby).
- **Measured against the reference:** side-by-side images against two official Rockstar GTA VI screenshots (Vice_City_24 = ref_a, Vice_City_06 = ref_b; the two images attached to the request did not arrive), numbered proofs, and the five biggest remaining gaps in plain words are in `shots/v23-EVIDENCE.md`. The build is still a low-poly game next to the reference: people, cars, paving and facade detail are the largest gaps.
- **Not proven:** Windows behaviour (the zip is built and hashed but not run on Windows), real GPU 60 fps, a physical controller, sound by ear.

Proof for every claim and the list of what is not proven: `shots/v23-EVIDENCE.md`. Update 18 (v2.7.0): release notes on GitHub and `shots/v22-EVIDENCE.md`; Update 17 (v2.6.0): release notes on GitHub and `shots/v21-EVIDENCE.md`; Update 16 (v2.5.0): `shots/v20-EVIDENCE.md`; earlier updates: `shots/v19-EVIDENCE.md`, `shots/v18-EVIDENCE.md`, ...
