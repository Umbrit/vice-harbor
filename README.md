# Vice Harbor - Windows Desktop App

Update 29 (v3.8.0), "real people up close": a close-detail layer for people within 8 m (joints, neck, collarbone, chest, back, hands with five fingers and a thumb, shoes with soles), a face layer (lids and iris, brows, nostrils, lips, jaw, ears, hair cards, pore shader) shown only within 8 m, solved finger holds for the steering wheel, gun, phone and cup, a walkable four-step Ocean Drive hotel stoop with planted feet, cloth folds with seated and leaning drape, and a night-only pink hotel wash that closes the ref_b sky band R/G gap.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (219,556,144 bytes / 209.4 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **SHA-256 of the zip:** `37dd53f0905845e1e67b9e4b2282b348d09f4562948e69563bdea9e5f7ec57eb`
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v3.8.0
- **Evidence file (numbered proofs, numbers, pictures in `shots/`):** shots/r28-EVIDENCE.md

## New in Update 29 (v3.8.0) - "real people up close"

- **1. Four-pair MAD, one change at a time, high tier, 640 x 360 (`shots/r28_mad_card.png`):**

| variant | ref_a | ref_b | ref_c | ref_d | delta vs base |
|---|---|---|---|---|---|
| base: v3.7.0 look (R28 levers off) | 73.03 | 53.18 | 62.96 | 69.00 | reference row |
| + people (close-detail layer <= 8 m) | 73.85 | 53.18 | 63.06 | 69.01 | +0.82 / 0.00 / +0.10 / +0.01 |
| + steps (hotel stoop) | 73.79 | 53.22 | 62.89 | 69.88 | +0.76 / +0.04 / -0.07 / +0.88 |
| + hotel wash, washK 0.6 (shipped) | 73.79 | **52.29** | 62.84 | 70.78 | +0.76 / **-0.89** / -0.12 / +1.78 |
| + hotel wash, washK 1.0 | 73.73 | 52.54 | 62.83 | 71.06 | +0.70 / -0.64 / -0.13 / +2.06 |
| combination: people + steps + wash (washK 1.0) | 73.81 | 52.49 | 62.47 | 73.71 | +0.78 / -0.69 / -0.49 / +4.71 |
| R27 ship row (v3.7.0, separate run) | 72.90 | 53.21 | 62.82 | 68.47 | -0.13 / +0.03 / -0.14 / -0.53 |

  - The harness is live (paused captures skip the R24 / R26 state, so all rows are unpaused, acc 2, as in R27). Rows that no lever touches still move: +0.70 to +0.82 on ref_a for every row after base, and +0.88 / +1.78 / +2.06 / +4.71 on ref_d growing with elapsed time (clouds and traffic move). The v3.7.0 base re-measured in this run differs from the R27 ship row by +0.13 / -0.03 / +0.14 / +0.53.
  - Read against that drift: people is neutral (ref_b 0.00, ref_d +0.01, ref_c +0.10); steps is neutral (ref_b +0.04, ref_c -0.07); hotel wash is the only lever that moves ref_b (-0.89 at washK 0.6, -0.64 at 1.0) and ref_c (-0.12 / -0.13). Nothing was reverted. washK 1.0 was dropped for 0.6 (exact reference sky R/G, better ref_b MAD). Cloth has no row: it changes only the hero coat and the four reference views hide the player.
- **2. ref_b band R/G fixed at source (`public/round28.js`, `r28-hotel-wash`):** night-only additive pink plane on the Ocean View facade at x = 193.05 (z 44.2-79.8, y 5.65-15.6, colour 0xff3f9e), opacity = night * 0.40 * hotelWash * washK, visible only when night > 0.02. No global grade. ref_b sky band R/G **1.46 -> 1.86** (reference 1.86, gap -0.40 -> 0.00), far buildings 1.50 -> 1.61 (ref 1.67), mid 1.17 -> 1.18, street 1.06 -> 1.07, pavement 2.08 -> 2.09. ref_b MAD 53.18 -> **52.29**. washK 1.0 gives 2.03 (+0.17) and MAD 52.54. Card: `shots/r28_wash.png`.
- **3. Close-detail bodies within 8 m (`public/round19.js`, mesh `r28-body-hi`):** base close body 5,936 tris (casual-man) + about **4,500** hi tris = about **10.4k** tris per close body; one hand **1,120** tris (5 fingers + thumb and nails, both hands); shoes with sole, heel and laces; neck tendons, collarbone, trapezius, shoulder blades, deltoid cap, elbow, wrist, knee + patella, ankle, placket, buttons, belt. Clothed chest uses the torso loft (no bump); a 3 mm pectoral swell is shirtless only. Measured: 7 actors on, **51,504** hi tris on screen. Cards: `shots/r28_body_cmp.png` (OFF | ON 1:1 crop next to ref_b and ref_d people).
- **4. Faces (`public/life.js`, mesh `r28-face-hi` + `r28-hair-cards`):** eyelids and iris, brows, wider nose with nostrils, fuller lips, jaw line, ears, 13 alpha-tested hair cards, pore shader. About **2.8k** extra tris. ON only within 8 m (`HI_R = 8`), 0 extra calls beyond 8 m. Before/after 1:1 crops at 1 m, 2 m, 4 m: `shots/r28_face_strip.png`.
- **5. Fingers (`attachHandGrips`, props on Hand_R, `shots/r28_contact.png`):** finger curls solved per finger. Middle and ring fingers close all four props: tip gap **0.00-0.01 mm**, wrap 120-179 deg (wheel r 19 mm, gun r 17 mm, phone r 13 mm, cup r 36 mm). Index and little finger: 0.0-0.3 mm on the cup, **6.3-11.6 mm** on wheel, gun and phone (their knuckles sit 12-16 mm off the thin prop in the A-pose hand). Hand targets for the drive and cup poses are solved by a small arm IK.
- **6. Feet on steps (`buildStoop`, `R15.setSteps`, `shots/r28_cloth_steps.png`):** new 4-step stoop at the Ocean View lobby (z 62.0, x 193.42-195.25): landing **0.79 m**, steps **0.63 / 0.47 / 0.31 m** above the 0.15 m sidewalk. Round 15 `groundAt` / `updateGround` use the step hook. Player walk: x 195.53 -> 193.80, ground 0 -> **0.79 m**, step-ups **4**, mean foot height error **1.64 cm**. 4-step stair (R20 demo): 4 step-ups, mean slip **0.16 cm**, foot height error **0.57 cm**.
- **7. Cloth (`hemMaterial` v2, `OUTER_FOLD`):** 6 mm fold ridges on coat and skirt, 50 mm hem sway on walk (R12); seated spread 45 mm + hem drop 36 mm; lean push 1.6-27.3 mm. Lean: wall gap **27.2 mm -> 0.0 mm** (1-2 verts in contact). Seat: nearest coat-back vertex **28.9 mm** above the seat plane (hips - 10 cm) before the drape, and **6.0 mm -> 1.2 mm** at a 0.46 m seat in the probe run (the number depends on where the plane cuts the hem: the weak number of the round).
- **8. Budget (same probe as R27, 1280 x 720, one frame, renderer.info reset):** calls low **312** (budget 514), medium **450** (631), ultra **616** (914) are inside; **high 618 (budget 590) is 28 calls over** (4.7 %) because the close-detail layer adds about 3 calls per actor within 8 m plus shadow passes and the stoop (4 boxes). Tris: 553,740 / 1,008,768 / 1,511,407 / 1,494,095. Clean standard 612, clean clean 608 (R27: 539 / 533). The LOD keeps hi detail at 0 extra calls beyond 8 m.
- **9. Limits (not proved):** real Windows GPU frame rate (all numbers are VM SwiftShader); photoreal faces or bodies (still low-poly, cartoon-styled); index and little finger wrap on wheel, gun and phone; seat contact at an arbitrary seat height; one stoop only; MAD noise below about +-0.8 on day pairs.

## Earlier: Update 28 (v3.7.0)

Four pairs 640 x 360, v3.6.0 to v3.7.0: ref_a 73.07 to 72.90, ref_b 54.57 to 53.21, ref_c 62.69 to 62.82, ref_d 70.17 to 68.47. Condo time-of-day (condoDay), daySky v2, nightSky nD, sand highlight measured (no roll-off), autoprobe frame rate file on plain launch. Budget: low 311, medium 415, high 557, ultra 571 calls (all inside). Evidence: shots/r27-EVIDENCE.md. All content of Updates 1 to 28 is included.
