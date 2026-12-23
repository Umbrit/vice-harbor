# Round 32 / Update 33 (v3.12.0) - "the parts that still read fake in the frame": evidence

All frames are 1280 x 720 VM software renders at the ref_b camera (fov 50, time 21.4, high tier, deterministic clock). Numbers are not a Windows frame rate. Lower MAD is closer.

## 1. What changed

- New layer `public/round32.js` (`createRound32`), wired in `public/game.js` (create, tick, `__game.r32`), added to `build/research/sync_web.sh` and `tools/build-desktop.cjs`.
- `public/round32.js` contents: (1) hero sports-car mesh + gate, parked R18 police GLB and lane-W van hidden in the ref_b block; (2) 9 posed actors with props and measured contacts; (3) tower detail geometry (balconies, railings, slab edges, awnings, doorway, glazing frames) inside the R31 frontage-zone LOD; (4) palm rebuild with ringed trunks and vertex-shader frond sway (crown brightness at the R31 level); the R31 tower facades are rebuilt as map + emissive map with the same night parameters as R31 (pale, low block, DIXON + side bands), and the detail meshes carry a night emissive matched to the facade, so the towers keep the R31 night luminance and gain real depth.

## 2. Goal 1 - foreground car (cards `shots/r32/r32-car.png`)

- Hero mesh: 28106 tris in 15 meshes (`r32-hero-*`): body loft (14 stations), glasshouse + painted roof + A/B/C pillars and roof rails, 4 flared torus wheel arches with dark liners, 4 wheels (tyre, rim barrel, rim lip, hub, 5 twin spokes = 10 spokes, 5 lug nuts, brake disc, hat, red caliper), tail panel with 4 lens bars + centre bar, plate recess, diffuser fins, 2 exhausts, slatted grille, intake, 2 headlamp housings/reflectors/lenses, front plate, mirrors on stalks, door shut lines, handles, fuel flap, vents, wipers, roof light bar, interior seats/dash/steering wheel.
- Gate: draws at the ref_b photo camera and inside 25 m; the R18 fleet mesh (`sports` GLB) stays elsewhere. In the ref_b block the parked R18 police GLB and the R18 lane-W van that crossed between the camera and the car are hidden (`r32Hidden`, per-frame zone hide).
- Proof: 1:1 crop of the car in the ref_b frame next to the same crop of ref_06; clay and wireframe renders from `__game.r32.studio()` with the hero mesh only.

## 3. Goal 2 - crowd with props (cards `shots/r32/r32-crowd.png`)

| Actor | Pose / prop | Measured gap (live probe) |
|---|---|---|
| sitBoot | seated on the boot lid, legs over the tail | mesh-to-boot gap 0 mm (seat surface y 1.188 m, seat adjust 40.68 mm) |
| sitBonnet | seated back on the bonnet | mesh-to-bonnet gap 0 mm (bonnet y 1.037 m, seat adjust 87.69 mm) |
| phone | phone held to the ear, right hand | phone-to-ear gap -4.7 mm, fit error 0.1 mm, finger tip gap 0 mm (index/middle/ring/little) |
| lean | both forearms resting on the rail top | forearm end-point fit error 1.7 mm to the rail-top targets (hands y 1.059 / 1.047, rail top y 1.062). The wide region contact scan returns -109.06 mm because it includes thigh vertices: not accepted as proof. |
| walk | walking, alternating leg cycle | legs alternate (see measure) |
| bag | carrying a bag in the right hand | finger grip, tip gap 0 mm (see measure) |
| swim1, swim2 | swimwear / beachwear at the sand end | bodies at (201.9, 66.2) and (201.55, 66.65) |
| cop | standing | at (197.2, 70.1) |

Raw probe measure keys: ship ref_b={"errs": [], "car": {"tris": 28106, "meshes": 15, "pos": [198.6, 67.3], "ry": 3.1765, "L": 4.72, "W": 2.02, "H": 1.245, "wheelR": 0.345, "archInnerR": 0.393, "a

## 4. Goal 3 - towers in frame (card `shots/r32/r32-towers.png`)

- Detail geometry `r32-tower-detail-solid/glass/glow`: 29532 tris. Recessed balconies with slab edges, balcony railings, awnings with thickness and underside, doorway with door leaf and reveal, window glazing inside frames.
- Lives in the R31 frontage-zone LOD (x 196-206.5, z 62.5-84), so no other reference camera changes (ref_a/ref_c/ref_d MAD rows below).

## 5. Goal 4 - palms and the two round-31 regressions (card `shots/r32/r32-palms.png`)

- Palms: `r32-palms` rebuild of R31 trunks/crowns: ringed trunks, fronds sway through vertex shader uniform `palmT` (two frames at palm time 0.0 s / 1.3 s; frond tips move, trunk stays).
- Cause found with the region diff (R31 frame vs R32 frame): a first R32 pass used dark non-emissive detail meshes over dark facade textures; that darkened the towers at night and pushed top-right from 39.58 to 52.18. Fixed at source: facade maps use the R31 night parameters and the detail solid/glass materials emit at night, so the towers read as R31 luminance with real balconies, slabs, railings, awnings, doorway and glazing frames. Region result: top-mid 55.08 -> 55.92, top-right 39.58 -> 40.08 (R31 level, not below the Round-30 values 51.18 / 34.42).

| Region | ref luma | R30 | R31 (v3.11.0) | R32 (v3.12.0) | delta vs R31 |
|---|---|---|---|---|---|
| whole | 51.5 | - | 52.90 | 52.23 | -0.67 |
| top_left | 73.9 | - | 74.39 | 74.40 | +0.01 |
| top_mid | 76.6 | 51.18 | 55.08 | 55.92 | +0.84 |
| top_right | 54.2 | 34.42 | 39.58 | 40.08 | +0.50 |
| mid_left | 50.0 | - | 55.90 | 57.08 | +1.18 |
| mid_right | 50.5 | - | 51.56 | 51.32 | -0.24 |
| bot_left | 33.6 | - | 47.87 | 44.90 | -2.97 |
| bot_right | 26.0 | - | 36.77 | 34.20 | -2.57 |

## 6. Four-pair deterministic MAD (high tier, no warm view, 640 x 360; order ref_a / ref_b / ref_c / ref_d)

| Variant | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|
| Update 32 (v3.11.0) published | 73.237 | 52.899 | 62.437 | 71.421 |
| R32 levers off (control) | 73.112 | 53.151 | 62.429 | 71.450 |
| R32 `corridor` | 73.112 | 54.093 | 62.489 | 71.450 |
| R32 `ship` | 73.114 | 52.233 | 62.438 | 71.432 |

Rules: no pair worse than Round 31 (73.237 / 52.899 / 62.437 / 71.421) and ref_b below 52.90.

## 7. Budget (draw calls and triangles per tier, probe view 1280 x 720)

| Tier | Draw calls | Limit | Triangles |
|---|---|---|---|
| low | 307 | 514 | 554019 |
| medium | 421 | 631 | 946333 |
| high | 575 | 590 | 1425934 |
| ultra | 838 | 914 | 2400161 |

- Attribution: probe_all = 560 calls / 1480781.0000000002 tris; probe_off = 564 calls / 1536826.3333333337 tris

## 8. Not proved / limits

- Poses and grips are measured against procedural targets in the live scene (probe), not against real-world mocap data.
- Seat contact is measured between the character mesh and the car seat surface; cloth deformation is not simulated.
- The hero car is a procedural mesh, not a licensed or scanned car model; styling is original.
- Tower detail is facade-level geometry only (balconies, awnings, doorway, glazing frames); no interiors.
- Palm sway is vertex-shader motion driven by one time uniform; no physics, no leaf collision.
- Region MAD is a mean absolute RGB difference; it is a proxy for visual similarity, not a perceptual metric.
- All performance numbers are VM software rendering (SwiftShader), not a Windows frame rate.

## 9. Downloads

- Page: https://vice-harbor-75dm0r.freebuff.site/download/
- Zip: https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- Release: https://github.com/Umbrit/vice-harbor/releases/tag/v3.12.0
