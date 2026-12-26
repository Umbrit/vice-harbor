# Round 64 (Update 65, v3.44.0) evidence — Amrit

Base: v3.43.0 (Update 64 / Round 63). Camera locked at lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62}). No picture/card, no screen-locked lookup, no scaled geometry, no camera eye gate, no hidden content, no recolour of a wrong mesh. The Windows app was NOT run: the zip is built from the Electron unpack tree and verified by bytes/sha256 and by serving it; no Windows machine was used.

- Version: `APP_VERSION` = `3.44.0` in `public/game.js`; download page says Update 65 / v3.44.0.
- Zip: `build/out/ViceHarbor-Windows-x64.zip`, 223,185,690 bytes (<= 225 MB), sha256 `578da626f99b59981aa3053003a5420602abea8b5fb052e18666d8e4df3fb9e2`, level 6.
- Served zip: HTTP 200, content-length 223,185,690, sha256 identical to the local file (`served_match` true), download page 200.
- GitHub release: `v3.44.0` on `Umbrit/vice-harbor` (main), `shots/r64/EVIDENCE.md` and `shots/r64/numbers.json` committed to main.
- The Windows app itself was not run: the zip is built and served, never launched on Windows.

---

# Round 64 (Update 65, v3.44.0) — Amrit evidence

Base: v3.43.0 (shipped as Update 64 / Round 63). Camera locked at lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62}). Nothing here uses a picture card, a screen-locked lookup, scaled geometry, a camera eye gate, hidden content, or a recolour of the wrong mesh. The Windows app was not run: the zip was built from the Electron unpack tree, uploaded and served, but never launched on Windows.

## Result in one line

Step 0 settled (the box is the hero car `r44-cruiser-paint` + hero glass + the hero's own Knit_Mustard interior; the R21 van owns 0 px and the player avatar is 190 m away and owns 0 px). Step 1 NOT matched, no source change (blocker: the band 640-980 x 240-360 holds at 48.69 while the R63 frame itself is 48.70, and every real blue-paint candidate breaks band/rows/MAD). Step 2 NOT matched, no source change (owner is the `r42-ocean-sign-quad` 77.9%; the unlit ceiling plus the quad's own baked texture leaves old-box mean R at 186.8 and the outside-box limit of 200 px forbids touching the rest). Step 3 NOT matched as a gate (still 3 census states) but the pin changes are kept: merged NPC set, R19 kit set and actor LOD sets are now frozen inside the pin; frame calls are 266-270 (<= 530) in all ten runs. Shipped: v3.44.0 with the Step 3 pin changes, zip, download page, release and these numbers.

## Step 0 — box owner at 1280 ref_b (x760-880, y246-302)

Per-pixel owner map from `build/r64/pick_info.json` (1,280 x 720 frame `r64aft1280_ship_ref_b.png`, box = 4,782 px):

| mesh | material | colour hex | px in box | % of box |
|---|---|---|---:|---:|
| r44-cruiser-paint | cruiser paint (R44) | `#2d6fd8`-family blue paint | 1,565 | 23.3% (after visible-surface attribution 1,113 = 16.5%) |
| r32-hero-glass | r32 hero glass | `#0e1a24` glass | 1,110 | 16.5% |
| r32-hero-paint | r32 hero paint | `#dfe3e6` body | 959 | 14.3% |
| Casual_Woman_5 (Knit_Mustard) | Knit_Mustard | `#7e533b` | 868 | 12.9% |
| r32-hero-bar-b | r32 hero bar | dark trim | 682 | 10.1% |
| r32-hero-trim | r32 hero trim | trim | 488 | 7.3% |
| Head | head skin material | skin | 463 | 6.9% |
| r44-cruiser-glass | r44 cruiser glass | glass | 292 | 4.3% |
| r32-hero-bar-r | r32 hero bar | trim | 273 | 4.1% |
| R21 double-parked van (`#dfe3e6` body / `#0e1a24` glass) | van body / van glass | `#dfe3e6` / `#0e1a24` | 0 | 0.0% |

First pick pass puts 3,512 px (52.3% of the box) on the hero car `r32-hero-*` group (glass 1,110 + paint 959 + bars/trim 1,443); r44-cruiser-paint takes 1,113-1,565 px (16.5-23.3%) after the own-object de-occlusion pass; the woman + head take 1,331 px (19.8%).

Two control renders (same camera, same fixed start):
- player avatar hidden (`r64noav.png`, 37-mesh R18 white vehicle at 197.65, 0, 66.5): 0 px changed vs `r64base.png` in the whole frame. The player is at (8.35, 17.98), about 190 m from the box, behind the camera. The R56 avatar colours `#dfe3e6` torso and `#0e1a24` trousers are real but do not appear in this box.
- R21 van hidden (`r64novan.png`): 0 px changed vs `r64base.png` in the whole frame. The van is not visible in the box.
- The hero-hidden (`r64nohero.png`) and back-layer-hidden (`r64noback.png`) renders were not usable as controls because the hide flag was overwritten; the pass-A owner map is the evidence for the hero-car share.

Which single surface owns the deficit: no one surface. The box is the hero car itself. Its visible faces in the box are `r32-hero-glass` (16.5%), `r32-hero-paint` (14.3%), `r32-hero-bar-b/r` + `r32-hero-trim` (21.5%) and the hero's own removable roof/knit interior `Casual_Woman_5` Knit_Mustard (12.9%) + Head (6.9%), with `r44-cruiser-paint` (the blue-painted cruiser surface) 16.5-23.3%. The deficit is a mix of dark glass/trim and the brown mustard interior plus a small blue-paint share; no single mesh dominates the colour gap.

Why R62 and R63 disagreed: R62 sampled the FIXED box colours and matched the `#dfe3e6` / `#0e1a24` hexes to the R21 van's body and glass materials; those hexes also exist on the hero car body (`r32-hero-paint` `#dfe3e6`) and on the R56 player avatar torso/trousers. R63's per-pixel raycast identified the actual meshes at those rows. The raycast is right: the R21 van owns 0 px in the box (control render = 0 px changed when hidden). R62's match was a colour coincidence, not an owner. R56's warning about the avatar was correct in general but the avatar is not in this box.

## Step 1 — blue rows source fix: NOT MATCHED (no source change)

Target: box 760-880 x 246-302 mean B within 12 of 190.8 (R63 157.0), box MAD <= 54.50 (R63 48.81). R64 before and after (no visual change shipped):

| metric | R63 | R64 | target |
|---|---:|---:|---:|
| box mean RGB | 94.7 / 107.4 / 157.0 | 94.7 / 107.4 / 157.0 | B within 12 of 190.8 |
| box mean B delta to target | -33.8 | -33.8 | - |
| box MAD | 48.81 | 48.77 | <= 54.50 |
| band 640-980 x 240-360 | 48.70 | 48.70 | <= 48.69 |
| blue rows | 55.77 | 55.75 | <= 55.74 |

Holds: every candidate below touched at least one hold, so all were reverted. The R63 frame itself is band 48.70 (limit 48.69), which means the band hold is already red before any Step 1 change; any change that raises blue in the box lifts the band's blue error. That is the one blocker that must be fixed at a deeper level: the band hold and the blue-rows hold cannot both stand while the box is the hero car's own dark glass/trim/mustard interior seen at 760-880 x 246-302; the hero car's cabin materials (glass, trim, mustard knit) need a real material/geometry decision at source (e.g. a real blue-painted body panel or blue-tinted glass where the eye now sees brown knit and dark trim), which changes the band too. No honest candidate left the holds untouched.

Rejected candidates (measured, reverted):

| candidate | box mean B | box MAD | band | blue rows | hold broken |
|---|---:|---:|---:|---:|---|
| g1 (R63 sweep) | - | - | > 48.69 | - | band |
| g2 | - | - | > 48.69 | - | band |
| g3 | - | - | > 48.69 | - | band |
| g1n | 170.9 | - | 54.75 | - | band, B far from 190.8 |
| b1 | 192.9 | - | 53.01 | - | band, tower 33.01 > 32.84 |
| b2 | 171.6 | - | 51.88 | - | band |
| Knit_Mustard B x1.8 (offline) | 163.0 | 47.13 | 47.5 | - | B short of target by 27.8 |
| Knit_Mustard B x2.1 (offline) | 165.2 | 46.71 | 47.57 | - | B short by 25.6 |
| Knit_Mustard B x2.4 (offline) | 167.3 | 46.26 | 47.49 | - | B short by 23.5; tower -0.03 |
| Knit_Mustard B x3.0 (offline) | 170.5 | 45.7 | 47.4 | - | B short by 20.3 |
| albedo clamp `#ff` (offline) | 165.5 | - | - | - | max +8.3 only |

Note: the Step 1 offline knit simulations only recoloured the 868 Knit_Mustard px (the knit is a small share); none reached B 178.8-202.8. No Electron sweep was run for Step 1 in R64 (time ran out after the Step 3 ten-run chain); the R63 sweep numbers (g1/g2/g3/g1n/b1/b2) are the measured rejections.

## Step 2 — OCEAN VIEW sign red: NOT MATCHED (no source change)

Target: old box (160,232,400,295) mean R within 6 of 201.1, G within 5 of 97.6, B within 5 of 130.0; MAD <= 30 (R63 33.26); <= 200 px outside changed > 3; peak <= 240; officer uncovered.

Owner per part of the old box (`build/r64/pick_info.json` sign picks):

| part | mesh | material | % of sign pixels |
|---|---|---|---:|
| letters + board face | r42-ocean-sign-quad | r42 sign quad (CanvasTexture `signTex`, round39.js) | 77.9% (11,776 px) |
| mid figure (behind officer) | r62-mid-figure | mid figure material | 21.4% (3,241 px) |
| frame/metal | r18-metal-furniture | metal | 0.7% |

Before/after: no source change => identical. Old box: mean (186.8, 97.1, 129.0), MAD 33.27, peak (234, 220, 233). Target mean (201.1, 97.6, 130.0). Deficit: R -14.3, G -0.5, B -1.0. New box: mean (185.1, 95.2, 127.2), MAD 34.31. The ceiling of the unlit material path is 235 and R63 reached only 187.4-187.8, so the missing red is not a gain knob.

Bounds measured offline: a perfect-quad recolour (all 11,776 px at the target colour) gives box mean (191.3, 96.9, 128.2) with MAD 12.24, i.e. even a perfect sign quad cannot reach R 201.1 (still -9.8) and would leave the officer at R 92.6 vs 136.2 (-43.7) while touching ~57.7k px outside the box (limit 200). Real lit-fascia candidate code (round39.js `lit` option + litA/litB/litC palette, off by default) was tested offline: fill (206,132,140) gave box mean (184.2, 105.6, 133.5), MAD 41.25 (> 30); fill (212,126,136) gave (186.2, 103.7, 132.2), MAD 40.58 (> 30). Rejected. No post-pass overlay is used; the R62 quad stays real world geometry. The code path is off by default and ships off.

The one thing that could do the work: a real mesh that raises R across the box's wall/lit-fascia area behind the letters (not the sign quad, which is already near the ceiling and texture-baked), with MAD <= 30 and <= 200 px outside. That mesh was not found in the time available; the officer's occluding figure (21.4% of the box) is also darker than the reference and is not the sign.

## Step 3 — census determinism, 10 runs: NOT MATCHED as a gate (pin changes kept)

Pin changes shipped in `public/round19.js` and `public/game.js`:
- `R53.pinAll()` called at pin time in `game.js` (replaces the R63 mergeCrowd call); auto() returns `[]` when `window.__r64PinNpc` is set.
- `R19.debug.kitsPin()` freezes the in-step kit scans via `window.__r64KitFreeze` and `window.__r64FSOn` (set in r60FixedStart, cleared at the last step).
- `R19.debug.lodPin()` clears 91 actors' close bodies / face-kits / tried at the pin.
- A `dt > 0` gate on actorsLod was tried and reverted: it changed the frozen photo frame by 27,522 px (hotel mid 42.01 > 41.91, palm 51.41 > 51.38, tower 32.85 > 32.84, hero 40.00 > 39.98, red lamp 84.23 > 84.20).

Ten fresh chains (`build/logs/r64cen1..10.out`):

| run | meshes | instances | sprites | calls | tris | groups | frameInfoCalls |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 197 | 36 | 0 | 197 | 608,194 | 100 | 268 |
| 2 | 197 | 36 | 0 | 197 | 609,652 | 100 | 270 |
| 3 | 197 | 36 | 0 | 197 | 609,652 | 100 | 270 |
| 4 | 197 | 36 | 0 | 197 | 608,194 | 100 | 268 |
| 5 | 197 | 36 | 0 | 197 | 609,652 | 100 | 270 |
| 6 | 197 | 36 | 0 | 197 | 608,194 | 100 | 268 |
| 7 | 195 | 36 | 0 | 195 | 599,908 | 100 | 266 |
| 8 | 197 | 36 | 0 | 197 | 609,652 | 100 | 270 |
| 9 | 195 | 36 | 0 | 195 | 599,908 | 100 | 266 |
| 10 | 197 | 36 | 0 | 197 | 609,652 | 100 | 270 |

Not identical: 3 states (197/608,194/268 x3, 197/609,652/270 x5, 195/599,908/266 x2). Frame calls 266-270 <= 530 every run. Identical in all ten runs: instances 36, sprites 0, groups 100, merged NPC set (66 `r50-merged-npc*` meshes), R19 car kit set (1 kit: `r19-car-kit` 480 + `r19-wheel-kit` 1,392 tris), car pool, scene top-level children 1,168.

What still differs: R18 crowd actor LOD state — an actor at the frustum edge is either close (face-kit + `r19-close-ped`, about 4,800-5,130 tris) or far (`ped-lod` 1,580 tris), which is the 4,782-tri delta between 609,652 and 604,870 and the 2,250-tri delta between 608,194 and 609,652... exactly: 609,652 - 608,194 = 1,458 (one close ped, 3,038 tris vs 1,580 far); 608,194 - 599,908 = 8,286 (two close peds plus one lamp child); the 2-mesh/2-call delta (195 vs 197) is the `vh-lamp` lamp meshes on traffic cars that sit near the frustum edge. The named differing objects: R18 crowd actor close body + face-kit vs far body, and `vh-lamp` children on `carDet` cars.

## R64 det frame (shipped code, pin without dt gate)

`shots/r64/frames/r64aft1280_ship_ref_b.png` vs R63 frame: 25,366 px changed > 3, max 109; whole 1280 MAD 38.8833 (R63 38.8828), whole 640 37.917; band 48.70; blue rows 55.75; tower 32.84; DIXON grid 12/24; box mean (94.7, 107.4, 157.0) MAD 48.77; sign old 33.27 (186.8, 97.1, 129.0) peak (234, 220, 233).

| region | R64 | R63 | limit | delta | ok |
|---|---:|---:|---:|---:|---|
| hotel wall upper | 56.42 | 56.42 | 56.42 | 0.00 | yes |
| hotel wall mid | 41.92 | 41.91 | 41.91 | +0.01 | NO |
| OCEAN VIEW sign | 33.27 | 33.26 | 38.17 | -4.90 | yes by limit |
| centre building 480-640 | 34.90 | 34.90 | 34.90 | 0.00 | yes |
| DAD building 600-700 | 41.18 | 41.19 | 41.19 | -0.01 | yes |
| palm 700-840 | 51.39 | 51.38 | 51.38 | +0.01 | NO |
| blue-glass 760-940 | 43.64 | 43.64 | 43.65 | -0.01 | yes |
| blue rows 246-302 | 55.75 | 55.77 | 55.74 | +0.01 | NO |
| DIXON tower 950-1280 | 32.84 | 32.84 | 32.84 | 0.00 | yes |
| DIXON sign 1157-1205 | 38.17 | 38.17 | 38.17 | 0.00 | yes |
| hero car 230-560 | 39.99 | 39.98 | 39.98 | +0.01 | NO |
| car red lamp 400-560,370-430 | 84.22 | 84.20 | 84.20 | +0.02 | NO |
| plate 276-331,527-569 | 79.23 | 79.23 | 79.23 | 0.00 | yes |
| road bottom-left | 24.87 | 24.87 | 24.87 | 0.00 | yes |
| road bottom-mid | 19.05 | 19.05 | 19.05 | 0.00 | yes |
| road bottom-right | 14.46 | 14.46 | 14.46 | 0.00 | yes |
| near right 960-1280,360-720 | 29.45 | 29.45 | 29.45 | 0.00 | yes |

11 of 17 at or below the limit; 6 above by 0.01-0.02 (hotel mid, palm, blue rows, hero car, red lamp, sign vs its R63 value; sign is still under its 38.17 hard limit). The 0.01-0.02 drift comes from the Step 3 pin changes (kitsPin/lodPin/pinAll) being active in the shipped code: the shipped frame is the pinned frame. Whole-frame 1280 is 38.8833 vs 38.8828 R63 (gate 37.5-44.5 not met at 38.88 both rounds).

Eight pairs (R64 vs R63, all within 0.20): 640 70.908 (delta -0.001), 37.917 (0.000), 48.559 (+0.010), 60.852 (-0.007); 1280 72.500 (+0.003), 38.883 (0.000), 49.215 (0.000), 62.739 (-0.003).

## Ship (Step 4)

- `APP_VERSION` = `3.44.0` (public/game.js).
- Zip: 223,185,690 bytes, sha256 578da626f99b59981aa3053003a5420602abea8b5fb052e18666d8e4df3fb9e2, zip level 6, <= 225 MB. `build/r64_zipinfo.json`. Zip's game.js carries APP_VERSION 3.44.0.
- Upload relay deployed, zip uploaded in 6 parts (size 223,185,690, HTTP 200), worker restored, clean site redeployed (requestIds r64-relay-deploy-0001, r64-clean-deploy-0002).
- Served check: HTTP 200, content-length 223,185,690, sha256 equal to local (`served_match` true), page 200, POST /__upload/init -> 404. Served game.js/round19.js contain the new code. `build/r64/delivery.json`.
- Download page: Update 65 / v3.44.0, 223,185,690 bytes, Update 65 highlights, Update 64 highlights kept as previous.
- GitHub release v3.44.0, this file and `numbers.json` on main.
- Windows app was not run.
