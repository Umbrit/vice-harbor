# Round 76 (Update 76) — v3.55.0 evidence: a real sky, steady light, real sun shadows, real hotel fronts

Base: v3.54.0 (Update 75, R75). Date: 2026-12-27. Request: the sky and the time-of-day light are the same dull gradient / flat noon at every hour, there are no sun shadows, glass and paint do not reflect, and the Ocean Drive hotels are painted boxes. Rebuild them. Keep every R72–R75 gain, do not edit ref_b files, do not rerun the ref_b gate, keep cost level, report play-camera cost before and after, state caps. The four R73 shops and the BAYSHORE, Ocean View, Coral Sands and Starlite fronts must read right at 3 m and at 40 m; skyline towers behind with lit windows at night.

## What was wrong (v3.54.0)

- The sky was a single flat-colour dome (old `round12` / `env` gradient): no clouds, no sun disc, no stars, no moon; horizon and zenith barely differed.
- Time of day moved a sun colour and a fog tint but exposure, ambient, environment maps and sky did not move together: at 13:00 the sand and walls clipped to white; at 18:30 the light stayed neutral; at night the sky stayed bright blue-grey.
- Contact "blob" discs under cars and people were the only shadows; the sun cast nothing (shadow map off / tiny box, no receivers on the hotels).
- Hotel fronts were the R18 body boxes with the R18/R23/R39/R62 painted layers (corrugated fence texture, painted windows, fluted reed boxes over the shop glass, R39 portico planes): at 3 m they were flat painted walls with no windows, doors or shop glass.
- Behind the hotels: the R18 flat grey tower blocks, no lit windows.

## The edits

1. **`public/skyline76.js` (new, imported by `public/game.js`)**
   - `r76-sky`: opaque sky dome (1 mesh, 48×24 sphere, no depth write, renderOrder −100, follows the camera), composited in **display sRGB** inside one fragment shader and converted at the end through the exact inverse of the output ACESFilmic tone map (fit matrices `AIi` / `AOi` + 5 Newton iterations, `uExposure` uniform): base gradient (zenith → horizon), sun disc + wide and tight glow along `uSunDir`, **two fbm cumulus layers** (4-octave + 2-octave, billow, erosion, 3-sample sun-ward light march → lit tops, cool shaded undersides, silver rim at golden hour), cover `0.60 − cloudW·0.34 − rain·0.08`, slow wind drift; at night (gated by `uStars = night·(1−cloud)`): two sparse star layers, moon disc 0.036 rad + halo, warm pollution glow `uPollute·(1−y)^8·0.42` toward the city. The old sky dome is hidden at runtime.
   - Light override wrapping `env.update`: sun path sunrise 05:30, sunset 19:30, `ang = ((tod − 5.5)/14)·π`, `sunDir = (cos·0.82 + 0.26, max(elev, 0.02), 0.50)` (east bias so the west hotel fronts catch the midday sun); night / golden / day weights; sun colour and intensity `(0.34 + elev^0.55·2.10)·(1 − rain·0.55 − cloud·0.42 − storm·0.25)`; hemisphere `0.15 + d·0.54 + g·0.28 + n·0.50`; fill `0.08 + d·0.16 + g·0.12 + n·0.10`; fog colour = horizon colour, density moving with night / golden / rain / storm / cloud; **exposure** `expBase·mix(1, dayExp, d)` with `expBase = 0.93 + n·0.07 + g·0.04 − rain·0.05 − ov·0.05` and the R26/R72 daylight lever `env.r26.dayExp` (0.70 at noon) applied — this is the fix that stops the noon white-out; environment map key day / sunset / night, factor 1.0 / 0.95 / 0.35; state published to `env` (`day`, `night`, `dusk`, `sunY`, `isNight`, `exposure`, `envKey`, `envFactor`, `fogColor`).
   - Shadow volume: `sun.shadow.camera` half extent `round(shadowHalf·1.12) + 4` = **62 m High, 38 m Low** (from the game's own per-tier `shadowHalf`), ortho box centred up to 22 m ahead of the camera and snapped to the texel grid; 2048 px map High, 1024 Low.
2. **`public/facade76.js` (new, imported by `public/game.js`)** — Ocean Drive hotel fronts + skyline (details and caps below).
3. **`public/game.js`**: imports and inits R76 (`window.__game.r76`), `APP_VERSION = '3.55.0'`.
4. **`public/download/index.html`**: Update 76 · v3.55.0, zip size, summary and highlights.

ref_b files (`round18.js`, `round24.js`, `round31.js`–`round35.js`, `round39.js`, `round23.js`) are **not edited**. Old facade layers are hidden at runtime by name in `hideOld()`: `r18-hotel-trim`, `r18-hotel-glass`, `r18-hotel-lobby`, `r18-hotel-skirt`, `r18-hotel-metal-trim`, `r23-relief` (the fluted reed boxes that stood in front of the shop glass), `r39-hotel-facade` (incl. the Ocean View painted portico at x 193.97), `r62-lower-storey`, `r62-mid-figure`, `r42-ocean-sign`, `r28-hotel-stoop-mesh`, the `r18-neon-*` tubes, ground pools and 2 neon point lights, and the `r18-wallwash` planes. R23 / R39 / R62 add or re-show their meshes after R76 init (R39's per-frame zone code sets its zone meshes visible again), so `hideOld()` re-scans the scene during the first 25 s and every 4 s up to frame 240, and every matched object gets its `visible` property pinned to `false` (accessor) so a later write from ref_b zone logic cannot bring it back.

## Time of day (measured state at 13:00 and 21:36 in the perf runs, `build/r76/numbers_full.json` `light_after`; 06:00 / 18:30 from the weighted sweep)

| Hour | Sun elevation | Weights | Look |
|---|---|---|---|
| 06:00 | low, east over the sea | golden | warm low sun, pink-gold horizon, long soft shadows falling inland (away from the road), pastel clouds, clear dawn air |
| 13:00 | 57° (elev 0.99), sun 2.43, exposure 0.651, cloud cover 0.56, envKey day ×1.0 | day | deep blue zenith, white cumulus with grey-blue undersides, cream sand with texture, hard short shadows under cars, palms, people and awnings |
| 18:30 | 13° (elev 0.22) in the west behind the hotels | golden | deep blue-violet top, golden/pink lit clouds, orange horizon, warm wall tones, hotel shadows across the west pavement and the road, long palm and car shadows |
| 21:36 | below horizon (elev −0.46, moon sun 0.46), exposure 1.0, envKey night ×0.35 | night | deep navy sky, stars, dark clouds, warm red-orange pollution band over the city, moon disc with halo, lit windows (hotel 34 of 125, towers), neon and shop glow, reflections on wet road and glass |

## Play-view cost (1280 × 720, 13:00 and 21:36 clear, holdCam + teleport + setCam play cameras, `__game.r21.breakdown().all`, Electron 45.8.2 + SwiftShader)

Before = v3.54.0 web (`build/r75/fresh`), after = v3.55.0 web. Same harness and script (`build/research/sc_r76_perf.cjs`). Numbers are draw calls / triangles of the whole scene pass.

| Tier | View | Time | Calls before → after | Δ calls | Triangles before → after | Δ tris |
|---|---|---|---|---|---|---|
| High | beach, on foot | 13:00 | 707 → **706** | −1 (−0.1%) | 1.302M → **1.321M** | +19.2k (+1.5%) |
| High | Ocean Drive street | 13:00 | 516 → **518** | +2 (+0.4%) | 1.497M → **1.516M** | +19.2k (+1.3%) |
| High | beach, on foot | 21:36 | 743 → **742** | −1 (−0.1%) | 1.323M → **1.343M** | +19.2k (+1.4%) |
| High | Ocean Drive street | 21:36 | 608 → **610** | +2 (+0.3%) | 1.494M → **1.514M** | +19.2k (+1.3%) |
| Low | beach, on foot | 13:00 | 384 → **388** | +4 (+1.0%) | 0.589M → **0.622M** | +33.6k (+5.7%) |
| Low | Ocean Drive street | 13:00 | 263 → **270** | +7 (+2.7%) | 0.648M → **0.682M** | +34.3k (+5.2%) |
| Low | beach, on foot | 21:36 | 396 → **400** | +4 (+1.0%) | 0.626M → **0.660M** | +34.0k (+5.4%) |
| Low | Ocean Drive street | 21:36 | 296 → **302** | +6 (+2.0%) | 0.654M → **0.687M** | +33.5k (+5.1%) |

- Reading: cost stays at the v3.54.0 level. High tier draw calls are −1 / +2; Low tier +4..+7 (sky dome +1, towers +3, the instanced facade groups replace the 9 hidden old layers; the extra triangles are the rebuilt facade and the 3 merged tower meshes, +19k High / +34k Low). Logs: `build/logs/r76_perf_{after,before}_{high,low}.log`; table source `shots/r76/numbers.json` (`build/r76/numbers_full.json` untrimmed).

### Caps and batching (R76 additions)

| Element | Cap / batching |
|---|---|
| Sky dome, clouds, sun, stars, moon, pollution | 1 opaque mesh (`r76-sky`, 48×24 sphere, ~2.3k tris, no depth write); everything else lives in its fragment shader — 0 extra draw calls, no textures, uniforms only |
| Window frames | 1 InstancedMesh ×125 (merged unit: jambs, head, sill, mullion, transom, eyebrow) |
| Window glass | 2 InstancedMesh (lit 34, dark 91 = 125 windows, 2 tris each), roughness 0.045, envMapIntensity 1.05 × day/sunset/night factor, emissive `n·1.20` (lit share 0.24) |
| Balconies | 2 InstancedMesh (rail unit ×26 with 13 balusters + rails + posts, slab ×26) |
| AC units | 1 InstancedMesh ×22 |
| Pilasters / door pulls | 1 InstancedMesh ×43 fluted pilasters with capital and plinth, 1 InstancedMesh ×12 handles |
| Walls, trim, metal | 4 merged meshes: `r76-wall-brick` (Coral Sands), `r76-wall-stucco` (other 5), `r76-trim`, `r76-metal`; 2 wall bump maps (canvas brick / stucco) |
| Shopfronts | `r76-shop-windows`: 42 bays + 6 lobbies in 1 mesh (1 call), 1024×512 atlas of 8 interior cells (2 surf shop, 3 reception, 6 bar, 7 café, 0/1 shelves), emissive `0.06 + n·1.10`; `r76-fascia` 1 call (1024×512 name atlas, 8 names, readable both ways, emissive `0.10 + n·0.80`), `r76-awnings` 1 call ×24, `r76-neon` 1 call, `r76-streaks` 1 call ×82 dirt streaks (opacity `0.50 − n·0.22`) |
| Skyline | 3 merged meshes (`r76-skyline-0..2`), 33 towers (front rank x 156–178, back rank x 116–148, 5 extras), 12 m × 12.8 m UV grid, 3 canvas textures with emissive lit-window maps, emissive `0.02 + n·1.25` |
| Shadow | 1 directional shadow map: 2048 High / 1024 Low, ortho half 62 m (High) / 38 m (Low), texel-snapped centre ≤ 22 m ahead of the camera |
| Hidden old layers | 11 name groups + `r18-neon-*` (tubes 0–5, 6 ground pools, 2 point lights) + `r18-wallwash` planes; ref_b files untouched |

## Evidence shots (`shots/r76/`, 1280 × 720, High, final web)

- **Play cameras, HUD on, same two spots at the four hours**: `after_play_beach_06.png`, `after_play_street_06.png`, `after_play_beach_13.png`, `after_play_street_13.png`, `after_play_beach_1830.png`, `after_play_street_1830.png`, `after_play_beach_2136.png`, `after_play_street_2136.png`; v3.54.0 twins `before_play_*` and cost-run twins `after_high_*.png` / `before_high_*.png`.
- **Hotel fronts at 3 m (13:00, front-on)**: `after_front3m_starlite.png`, `after_front3m_coralsands.png`, `after_front3m_oceanview.png`, `after_front3m_bayshore.png`; v3.54.0 twins `before_front3m_*`.
- **Hotel fronts at 40 m from the sand**: `after_front40m_starlite.png`, `after_front40m_coralsands.png`, `after_front40m_oceanview.png`, `after_front40m_bayshore.png`; twins `before_front40m_*`.
- **Four R73 shops at 3 m**: `after_shop3m_{clothes,cafe,barber,pawn}.png`, and the row at 40 m: `after_shops40m.png` (R73 shop fronts with the R75 awnings/name plates, BAYSHORE to the left, skyline behind).
- **Window close-up with reflection**: `after_window_closeup.png` (Coral Sands first floor: lit room behind the glass, sheen of the sky, frame, balcony rail, brick and the CORAL SANDS sign).
- **Palm shadow on the road**: `after_palm_shadow_a.png` (07:45, palm trunks and fronds across the road and the kerb) and `after_palm_shadow_b.png`; dev shots `w_palm_a.png`, `w_palm_b.png`.
- **Sky alone**: `after_sky_day.png` (13:00: dome gradient + cumulus with shaded bases), `after_sky_dusk.png` (18:30: golden/pink clouds, orange horizon, deep blue-violet top), `after_sky_night.png` (21:36: stars, dark clouds, moon with halo, pollution band).
- **Skyline at night**: `after_skyline_night.png` (towers over the roofs with lit windows, moon in the frame), plus `after_play_street_2136.png` and `after_canyon_dusk.png`.
- **Dev / audit shots**: `v_*` (facade and light iterations), `w_*` (palm shadow, skyline night, street night), `x_*` (shop close-ups), `build/r76/atlas_shop.png`, `atlas_fascia.png`, `atlas_roomlit.png`.

## Honest limits

- Clouds, stars, moon and pollution are shader-only (no volumetric clouds); the sun disc and moon are drawn in the dome and can be hidden by a building.
- Shadow volume is 62 m (High) / 38 m (Low) half extent: beyond it there are no cast sun shadows (the bake-free falloff is unchanged). Shadow map 2048 High / 1024 Low: at 62 m the texel is 6 cm (High) / 12 cm (Low).
- At 06:00 the sun is over the sea (east): palm and building shadows fall inland, so the Ocean Drive road itself shows few cast shadows at that hour (expected; 07:45 and 13:00/18:30 show them).
- The R73 shop interiors (z 152.5–188) keep the R73 builds: readable name plates, framed doors and handles, R75 awnings and signs; the R76 facade skin and glazed shop bays cover the hotel strip STARLITE..BAYSHORE (z −15..151).
- Pre-existing art outside R76: the pale slab at the right edge of some up-east cameras (R31), the saturated flat beach towels/umbrellas (R18), the low-poly NPC bodies.
- Photo shots hide the 2D UI by display:none on every DOM node except the GL canvas; play-camera shots keep the normal HUD (the district title "VICE BEACH" appears in the play shots because the script teleports the player).
- ref_b files untouched, ref_b gate not rerun (instructed).

## Delivery (v3.55.0, 2026-12-27)

- Zip: `ViceHarbor-Windows-x64.zip` **223,275,530 bytes (212.9 MiB, 223 MB)**, sha256 `1e84732c9e237eea8b88e0aa778eb500c1a16a6f3f19d785e34e035d05ebea11`; Electron 45.8.2; under the 225 MB limit (v3.54.0 was 223,248,282 bytes).
- Site: https://vice-harbor-75dm0r.freebuff.site/download/ shows "Update 76 · v3.55.0", 223,275,530 bytes (212.9 MiB), zip 223 MB; the served zip (downloaded to `build/r76/dl.zip`) is 223,275,530 bytes with sha256 `1e84732c…ebea11` = the built zip; the upload relay is removed (POST /__upload/init -> 404); served `skyline76.js` / `facade76.js` are the new modules.
- Fresh unzip (`build/r76/fresh`, from the served zip) launched 1:1 in the Electron 45.8.2 harness: v3.55.0, High tier, **0 console errors** (console=84, errors=0, exceptions=0), R76 sky dome + facade + skyline active (`half` 62, 6 hotels, 125 windows / 34 lit, 26 balconies, 22 AC, 42 bays, 6 lobbies, 24 awnings, 33 towers, 82 streaks, 20 hidden old layers incl. r23-relief, r39-hotel-facade, r39/r62 pairs, wallwash x6, neon x6 + 2 lights, err null); real keys: prompt "Press E: Open the door of NEON THREADS", E opened the door (`clothes:1`), W walked in to [192.65, 0, 155.9] (insideShop "clothes"), S walked back out to [193.46, 0, 155.89] (insideShop null); pause menu reads v3.55.0 (`shots/r76/launch.json`, `shots/r76/launch_menu.png`, `launch_ingame.png`, `launch_walk_in.png`, `launch_walk_out.png`, `launch_pause.png`; log `build/logs/r76launch.out`).
- GitHub: `shots/r76/EVIDENCE.md`, `shots/r76/numbers.json`, `shots/r76/launch.json` on `main`; release https://github.com/Umbrit/vice-harbor/releases/tag/v3.55.0.
