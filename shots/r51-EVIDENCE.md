# Round 51 / Update 52 (v3.31.0) - evidence (compact; full: shots/r51/EVIDENCE.md)

Revert of the R32 actor merge in the shipped default (`mergeRoot()` stays behind `localStorage.r50_merge=1`), v3.31.0. Nothing hidden, no re-base, no gate/card/lookup, ref_b camera locked.

**Revert disclosure first:** the revert lands on R49 within noise but these sit over R49: 640 ref_a 70.857 (+0.004), 640 ref_b 40.170 (+0.018), 1280 ref_b 41.122 (+0.018), 1280 ref_c 49.213 (+0.011), 1280 ref_d 62.729 (+0.003), band 50.57 (+0.03), blue rows 57.5 (+0.03), hero car 40.39 vs 40.01 (car-light variant; R49 reps 40.01/40.37/40.07). Cause: session edge/AA drift of the same family as R48 vs R49, and the bimodal car light. On R49: 640 ref_c 48.557, ref_d 60.843; 1280 ref_a 72.457; rows 57.1; tower 33.63; near right 29.46; DAD 41.69; plate 79.23; blue-glass 43.85; OCEAN 62.38; grid 11/24.

## Pairs vs R49 lines (3 reps)
| res | pair | R51 | spread | R50 | R49 line | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_a | **70.857** | 0.0000 | 70.857 | 70.853 | OVER +0.004 |
| 640 | ref_b | **40.170** | 0.0186 | 40.169 | 40.152 | OVER +0.018 |
| 640 | ref_c | **48.557** | 0.0000 | 48.549 | 48.566 | MET |
| 640 | ref_d | **60.843** | 0.0000 | 60.852 | 60.851 | MET |
| 1280 | ref_a | **72.457** | 0.0000 | 72.455 | 72.458 | MET |
| 1280 | ref_b | **41.122** | 0.0059 | 41.120 | 41.104 | OVER +0.018 |
| 1280 | ref_c | **49.213** | 0.0000 | 49.211 | 49.202 | OVER +0.011 |
| 1280 | ref_d | **62.729** | 0.0000 | 62.730 | 62.726 | OVER +0.003 |

Band 50.57 (line 50.55; R49 50.54); rows 59.7 / 57.1 / 44.3 / 41.2; tower grid 11/24; DAD 41.70; near right 29.50; hero car 40.40; plate 79.20; blue rows 57.5; blue-glass 43.80 (48,52,55); OCEAN 62.40 (213,108,141).

## High tier (<= 560)
- Three fresh runs: high calls **583 / 576 / 608** (R49 571/579/568; R50 559/576/546).
- R19 close-ped batch: coded, one combined SkinnedMesh, default OFF (`localStorage.r51_cb=1`). At the high-tier camera [8.35,2.58,17.98] all 91 R18 actor groups are invisible (round18 hides actors d >= 82 m), city peds close 1 / imp 43; the batch had 1 active part, 2295 tris = 2295 source tris (no duplication), 92 parts adopted. The 44 close-ped rigs, 39 face-kit and 27 rig meshes are not drawn there -> no count gain and no crop proof possible -> not kept. Face-kit and 9-part rig steps not attempted. R32 actors untouched.

## Tower grid (11/24, no cell probe kept)
| cell | ren | ref | chDiff | MAD | cell | ren | ref | chDiff | MAD |
|---|---|---|---|---|---|---|---|---|---|
| r0c0 | 23,28,27 | 36,30,41 | -13,-3,-14 | 14.7 | r2c0 | 41,37,34 | 65,58,45 | -25,-21,-12 | 22.1 |
| r0c1 | 37,32,35 | 50,44,42 | -14,-12,-7 | 21.6 | r2c1 | 81,71,50 | 78,66,39 | +3,+6,+11 | 44.3 |
| r0c2 | 40,35,38 | 43,33,31 | -2,+2,+8 | 13.2 | r2c2 | 51,43,35 | 62,50,41 | -10,-8,-6 | 25.3 |
| r0c3 | 47,40,40 | 41,35,32 | +6,+5,+7 | 13.0 | r2c3 | 51,44,40 | 51,43,46 | +0,+1,-6 | 15.1 |
| r0c4 | 100,96,94 | 98,92,86 | +2,+4,+8 | 33.7 | r2c4 | 53,41,42 | 48,36,37 | +6,+5,+5 | 12.8 |
| r0c5 | 74,49,46 | 76,49,44 | -2,+0,+2 | 29.0 | r2c5 | 80,51,44 | 82,51,44 | -2,+0,+0 | 29.0 |
| r1c0 | 33,32,34 | 46,40,30 | -14,-8,+4 | 14.7 | r3c0 | 85,71,70 | 92,78,93 | -7,-7,-22 | 57.5 |
| r1c1 | 57,54,40 | 49,41,26 | +7,+13,+14 | 25.5 | r3c1 | 53,45,44 | 72,65,69 | -19,-20,-26 | 44.3 |
| r1c2 | 53,52,39 | 47,38,32 | +6,+15,+6 | 18.0 | r3c2 | 21,24,32 | 80,65,59 | -59,-41,-28 | 45.1 |
| r1c3 | 51,46,41 | 53,45,40 | -2,+1,+0 | 24.8 | r3c3 | 47,40,43 | 54,46,46 | -7,-5,-3 | 24.4 |
| r1c4 | 113,109,106 | 121,114,108 | -8,-5,-2 | 42.4 | r3c4 | 62,47,50 | 43,30,30 | +20,+17,+20 | 23.8 |
| r1c5 | 84,56,50 | 83,56,49 | +2,-0,+1 | 40.3 | r3c5 | 46,35,34 | 100,69,58 | -53,-34,-24 | 56.8 |

Covering objects per target cell (solid first hit, 9 pts each, `shots/r51/picks.json`; full 24 rows in `shots/r51/EVIDENCE.md`): r0c0: r43-tower-face 5, r31-towers 3, r32-palms 1; r0c1: r43-tower-face 7, r31-towers 2; r1c0: r31-towers 5, r43-tower-face 3; r1c1: r43-tower-face 5, r32-palms 3; r1c2: r43-tower-face 4, r32-palms 1, r18-cables 1; r2c0: r43-tower-face 6, r31-towers 3; r3c2: Head 5, Casual_Man_Body 3, r31-towers 1; r3c4: r43-tower-face 6, r31-towers 3; r3c5: Business_Woman_Body 3, r43-tower-face 3, r18-lamp-globes 1.

## Blue-glass and OCEAN sign: cover first, then levers
- OCEAN sign: 9 of 9 sample pixels covered by `r42-ocean-sign` / material `r42-ocean-sign` (MeshBasicMaterial, map, #f9f1f0, d 7.3-8.7 m). Lever `r39.set({signK})`: base (213,108,141) MAD 62.38; red 0.8778 -> (215,106,142) 62.85 (red does not come down); +green 0.8145 -> (215,98,144) 63.79; +blue 0.8381 -> (216,98,130) 64.29. G 98 and B 130 hit the targets; R stays 216 and MAD rises -> not kept.
- Blue-glass: the 8 sample pixels are covered by the palm in front, not by glass: `r35-palm2` crown (material `r35-palm2-crown`) 1 px, `r35-palm2` trunk (`r35-palm2-trunk`) 1 px, `r33-palm` instanced trunks (#8a7a64) 2 px, `r18-wire` lines 2 px, foreground R35 actor `Head` (#34323e) 1 px, far `r31-tower-dixon` (#302a29) 1 px. Lever `r35.setTune({palm2:{crown,trunk,crownEm}})`: mean (44,47,47) -> (46,49,48) -> (48,50,49); MAD 42.83 -> 43.28 -> 43.62; palm MAD 51.12 -> 52.03 -> not kept.

## Ship
- Zip: 219,678,875 bytes, sha256 d9c3bc5cadd2c8ffaec991d05141fc95ff57aa67616909b351ad2a0ce8ade9c1. Release v3.31.0. Download page Update 52.
- Probed and reverted/left off: R19 close-ped batch, OCEAN sign signK lever, palm2 blue-glass lever.
- Left: high tier <= 560; tower grid 24/24; OCEAN (201,98,130) red; blue-glass (67,60,68); hero car 40.39 vs 40.01; DAD 41.69 vs 41.60; band 50.57 vs 50.48.
