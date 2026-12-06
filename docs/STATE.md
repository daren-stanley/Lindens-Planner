# Lindens Planner — state

_Last updated: 6 Dec 2026 · app version v83_

## Current state
- v83 (6 Dec): new WC/utility option **W13** (appended, from Daren's sketch on W10): one 2.6 × 2.4 m utility (corridor + old WC walls gone, both old windows kept: `WE` 202–286 and `WN` 60–160), entered by the old kitchen door; 1.0 × 1.4 m WC (x 298–396, y 400–536) built into the hall corner, door on its west wall near the kitchen wall; WC west wall x 288 (just clear of the utility window) runs down to the front wall, closing off a low store under the winders (door from the utility). Hall starts x 406 (H2 `ci`/`RS` too). Rules: as W10 (S4/S5, not H4) but A3 or A4. Tested headless: rules, plan, 3D build, code round-trip. Daren to move his hall wardrobe fitting east on page 2 and check W13 in 3D.
- v82 (3 Dec): VR **stepped stick movement, on by default** (`xrStep`, 50 cm hop every 0.3 s, stick click = 1 m; instant height changes). Eye tab → Stick movement: Stepped/Smooth (localStorage `lindensMove`). Daren to try on the Quest, incl. stairs.
- v81 (2 Dec): VR lighting fix. Lamps glowed everywhere because light range is compared in view space (metres, rig x100); `w3LightsPool` now divides it by the rig scale, uses 3 real lights in VR and hides unused ones (jerky menu: suspected frame rate, not measured). VR snapshots restore full range. **Daren to test on the Quest: glow gone? menu smooth with lights on and off?** If still jerky: lower framebuffer scale / VR shadows, then baked lighting.
- Single-file app: `index.html` (~3,930 lines). Plus `.nojekyll`. No build step.
- Latest release **v80** (2 Dec): **MB Board 3** from MB's revised drawings (GF/FF/loft "Proposed", 2 Dec). Shared Supabase board `MB Board 3` (id c9550b31…, v1, author Daren): `LND-76D53D16158E53A4-0000000`, fit code holds only door/window types (sliders on the 3.45 m and living 2.0 m openings, double doors on the garage and hall, bifold coat store). No furniture (Daren adds it), FP/PL left unpicked (no pillar drawn).
  - New options (appended): **S7** (S5 moved ~33 cm west: 9 W + 2 winders + 1 N, 13 risers; new 0.85 m landing window, old ones blocked), **H5** (1.45 m double fire doors x 559–705; living side door closed via `livDoor(c)`), **W12** (utility + L-shaped WC under the winders + 0.65 m coat store; S7⇔W12 rule), **P5** (3.0 × 2.0 m porch, window + door, open to hall), **R12** (flat roof, one 1.6 × 1.0 m rooflight, 1.85 m window + 3.45 m sliders, 2 m full-height picture window in the east end, living rear = 2.0 m slider), **F3** (F1 + full-height sandblasted glazing each side of the chimney; uses F1 living layouts), **E14** (E13 with a 2.35 m window), **B4** (2.2 × 2.4 m bathroom, west window blocked; B1 not with S7), **L7** (loft stair over S7 with winders; 3.3 m front dormer `DORM.wx` window 1.8 m), **LO13** (roof space, no rooms, no rear dormer `DSP [0,0]`; L7⇔LO13).
  - Changed: **D4** wall now y 316 (rear bedroom 2.9 m), lobby to 505 (`eastBlock(x0,yw,ly)`); **G4** rear window x −306…−185, 2.4 m double front doors.
  - Daren's calls (2 Dec): stair/bathroom/hall/master window → new options; D4/G4 → modify; side glazing → F3.
  - Not modelled: extension parapet; the loft's existing trusses (roof space is an open floored room); sandblasted glass looks clear (set a finish on page 2 if wanted). Dormer depth isn't on the drawing (cut plan) — kept L6's 2.4 m-at-stair-top depth.
  - Tested headless: rules (all boards still valid), plans, 3D build (main stair head 2.01 m, loft stair 2.41 m), door types resolve. **Not seen on the phone yet.**
- v79 (1 Dec): **Lighting, phase 1.** Page 4 · Lighting (19 light types in `CAT` group 'Lighting', `LGT`, `w3Lights`, 💡 + circuit buttons in 3D/VR, independent of the sun). Block `v79: lighting` before the page-3 section.
- v78 (1 Dec): Room anchor diagnostics (which pair too close, live distance readout, short room pair keeps model spots).
- v77 (1 Dec): boundary fence lowered to 1.2 m (boards 110 cm on a 10 cm gap, posts 125 cm).
- v76 (1 Dec): Quest keyboard fallback (⌨ button, `prompt()`), VR passthrough (**B**, `xrPass()`, `immersive-ar`), Room anchor tab (`xrAncStep`), fireplace finish target `{k:'fire'}`, site boundary + fences (`SITE_BND`, `w3Site`, fence 1.2 m from v77). Scale checked: model is 1:1 in VR.
- v75 (29 Nov): fitting **Corner walk-in larder** (`larder`, 114 × 114 × 197 cm, pentagon, doors on the cut corner — check against the real unit).
- v74 (29 Nov): VR wrist menu in tabs (`XR_TABS`, `XR.page`), live sun "Now", VR Finish tab (controller ray `finHit`), VR Save tab (needs the passcode remembered).
- v73: VR board switcher (Boards… page, `bdLoad` with `W3.keepView`).
- v72: flicker fix (polygonOffset per role in `w3Build`).
- v70–v71: R8 Velux turned + R11 flat roof (`EXT_FLAT`), panes 180 × 50 cm.
- v69 (29 Nov): **VR fixes after Daren's first Quest 3S test.**
  - Cause of the missing wrist menu and walls/fittings vanishing up close: three r149 `setProjectionFromUnion` uses the eye distance in world units, so with the rig scaled ×100 the culling frustum's near plane sat ~2.5 m out and anything wholly inside it was frustum-culled (confirmed headless: menu outside the union frustum). Fix: `xrCull(false)` on entry (and after `w3Build` in VR), `xrCull(true)` on exit; menu/rays/controller boxes never culled.
  - Real (room-scale) walking can no longer put the head through walls: `XR.lh` = last clear head spot; if the head moves into `w3Blocked`, the rig shifts back (one axis first, so you slide along walls). `XR.placed` skips it after teleports/turns.
  - Eye height (`xrSeatCal`/`xrOff`/`xrAdj`): calibrates after 36 frames (was 3, pose may not be ready). Seated = eyes at 1.6 m; Standing = real height, but if the headset reports eye height < 1 m (no floor level → the "on the ground" view) it also lifts to 1.6 m. Menu shows eye height, −10 cm / Reset / +10 cm (offset kept in localStorage `lindensEyeAdj`), plus **Exit VR**. Menu canvas 512×930 (`XR_MH`), sits 12 cm above the left controller.
  - Tested headless (IWER Quest 3): menu visible, no culled meshes in VR / all culled again after exit, no-floor case → 1.60 m, ±10 cm, room-scale walking into walls (0 frames with the head inside), Exit VR.
- v68 (28 Nov): **Doors & windows** per opening.
- v67 (27 Nov):
- v66: **master pick split in three** (STRUCT now 16 chars: `…,'A','ME','MD'`; CS[1] gains ME, MD; group First floor = L, M, ME, MD, N, B).
- v64: **MB Board 2 is now a shared (editable) board** in Supabase (id d10e01a2…, v1, author Daren; codes = the v63 preset). The "Start from a board…" built-in group now lists **only the Original house** (`bdMenu`: `built` = `DRAWN` '0' only). Other `DRAWN` en… (details in git history)
- v63–v65: MB Board 2 preset from MB Architecture P9100 rev P1 (W11 utility + WC under the flipped stair, M13 ensuite, now E13+D3); v64 made it a shared Supabase board and the built-in list shows only the Original house (details in git history).
- v62: **tap-to-finish in 3D** + share links retired.
- v61: 3D realism pass (items 1–4 of the 26 Nov plan).
- v60: **📷 Snapshot** on page 3 (bar button, key P, and a `📷 Photo` button on the VR wrist menu next to Daylight map). `SHOT` block just before the three.js scene section: `SHOT.want` is set, the next `w3Frame` calls `w3Snap()`, which re-renders the scene from… (details in git history)
- v59: (1) **Original house** (built-in `DRAWN` '0') fittings code: the 3 stray first-floor `screen` items removed (an L of two in the master bedroom at x 71/115, y 302/345, and one on the landing at x 241, y 548); re-encoded with `fitCode`, other 22 items and… (details in git history)
- v58: (1) **LO12** bedroom wall + door moved 1 m east: office x 236–560 (3.2 m), bedroom x 570–1059 (4.9 m), door `D(2,560,300,570,380)`, windows x 288–508 / 694–934. (2) **Loft-stair walk fix**: the "stuck before the corner" was the **H2 fire-screen glass** … (details in git history)
- v57: **VR (WebXR) for the Quest 3S** on page 3. "Enter VR" + Standing/Seated buttons (`#w3vr`, shown only if `isSessionSupported('immersive-vr')`). Code block `XR` / `xr*` just before the three.js scene section. Camera lives in `W3.rig` (scaled ×100 in VR, c… (details in git history)
- v56: new loft option **LO12** (appended, goes with L4/L5/L6 like LO11) = LO11 swapped. Store x 26–226 (`rs`, no dormer, door `D(2,226,291,236,371)` under the ridge); office x 236–460 is one room with the stair corridor (no wall at x 370–380), arrival `ci` 38… (details in git history)
- v55: original stair S1: the corner half landing was a floor-level `R(0,202,546,278,636,'ci')` room, so 3D showed a hole between the first step and the flight. Now `ST(…,'S',1)` + flat `WD(0,202,546,278,636,278,546,1)` + 12 E: landing raised in the run; 15 ri… (details in git history)
- v42–v54 (details in git history): L4 loft stair + LO11 (v42); W10 utility/WC (v43); FP5 three-sided fire + DS telescopic slider, 7-char fit code (v44–45); floor areas + stairs cards (v46); sun simulator, `SUN_ENV`, `SITE.bx` (v47); Velux zones + daylight map… (details in git history)
- Gotcha: share codes store each option's list position, so append new options to the END of a slot's `opts`.
- Three pages work: structure (1), fittings (2, unlocked once every structure slot is picked), 3D walk-through (3).
- Shared boards live on Supabase "lindens" (`boards`, `board_versions`, RPCs `save_board` / `delete_board`). Publishable key is in the page (fine — RLS/RPC guarded).
- Share codes: structure code + fittings code (base64url per item), both synced to the URL hash.

## Section map of index.html (approx. line numbers — re-grep if edited)
| Lines | Section |
|---|---|
| 1–180 | CSS (two `<style>` blocks; `#w3sun,#w3dl,#w3shots` styles) |
| 181–280 | HTML shell; `APP_VERSION` ~195; page-3 bar (Finishes, Sun, Daylight map, Velux, Snapshot) ~238–250; `#w3fin` inside `#w3wrap` |
| 285 | catalogue (`SLOTS`; M/ME/MD ~353), rules ~430 |
| 480 | geometry (cm; x east from west outer corner, y south from rear face); svg floor plans `floorSvg` ~1075 |
| 1100 | `CAT` fittings catalogue, `DEFCOL`; page 2, fit code (`fitCode`/`readFit` ~1320), state, `render`, `setPage` ~1780 |
| 1945 | `W3` state, `MCOL`, `MATS` ~1956; `FCOL` + `fitParts` ~1981 |
| 2066 | `gen3d` (walls + skirting, trim, slabs, room floors, Velux roofs, stairs, wardrobes, fx, placed fittings `emit`, roof/dormers) |
| ~2630 | site boundary (`SITE_BND`, `w3Site`); sun simulator; daylight map; `w3VxUI` |
| 2100–2247 | v79 lighting block (`LGT`, `lightBody`, `buildPal`, `w3Lights`, `w3LightsApply/Pool/Set`), before the page-3 section |
| ~2810 | VR (`XR`, `xrInit`, `xrPass`, `xrAncStep`, `xrFrame`, wrist menu) |
| 2680 | snapshot (`SHOT`, `SNAPQ` shaders, `w3Snap`, strip) |
| 2771 | `w3Tex` textures (v62 lazy library) |
| 2858 | finishes (`FINC`, `finTap`, `finSetOn`, `finHL`, `finPanel`) |
| 2970 | `w3Build` (scene dispose, `surf`, `EXT`, UVs `tri`, `userData.src`), walk/collision, frame loop, `w3Start` |
| 3161 | shared boards (Supabase), then `init` |

## 3D detail — status
- Done in v61: textures, trim, better fittings, snapshot quality pass (see above). Left from the plan: (5) glTF furniture models (needs GLTFLoader + asset files in the repo) — only if the built-in models aren't enough.
- Budgets: Quest 3S browser ~150–200 draw calls, ~300k triangles at 72 Hz (shadows count twice). v61 is ~20k tris, ~130 meshes; if VR stutters, first merge colours per material (fewer buckets) or drop outlines in VR.

## VR — still to do
- Daren to try v79 lights on the phone (page 4 placing, 💡 in 3D at night) and the Quest (Home tab 💡, frame rate with 6 point lights; drop the pool to 4 in `w3Lights` if it stutters).
- Daren to retry the Room anchor on v78 and report the numbers: which pair is short, and does the live readout grow as he walks to the second spot? If it stays ~0, the controller position isn't updating (tracking at floor level / rc.c); if the model pair is short, the ray is hitting something near the first spot.
- Daren to try v76 on the Quest: ⌨ passcode box, B passthrough (does the Quest Browser give immersive-ar?), Room anchor in a real room (model vs real length — is the house still "small"?), fireplace colours, fence/boundary.
- If the house still feels small with matching lengths: perception (FOV/empty rooms); otherwise look for a units bug. Possible extra: persist the anchor with WebXR anchors (`anchors` feature) so it survives a new session.
- Daren to try v74 on the Quest: tabs readable/reachable, Finish tab pointing (ray length, picking far walls), Save from VR, Sun → Now.
- First real-headset test (v57, partly done 29 Nov): menu position/tilt on the wrist (`XR.menu` position 0,0.1,-0.02, rotation.x −0.55), walk speed, comfort on stairs, frame rate with sun shadows (drop to 1024 / `PCFShadowMap` if it stutters).
- Maybe later: teleport, controller models, passthrough tabletop model.

## Next steps
- Daren to check MB Board 3 on the phone (page 1 plans, 3D) against the drawings; open questions: centre the master window on the bed? garage door width; WC/coat-store detail.
- Lighting phase 2 (agreed 1 Dec): wall-wash glow for wall/cove/picture lights, strips as several emitters, room auto-layouts ("downlight grid" for a room), per-light warmth/brightness, exterior lights (porch, path); VR Light tab + ray-tap a lamp to toggle it; snapshots already include lights. Idea: show room darkness from the daylight map so you can read off "lights needed by hh:mm".
- Daren to try v68 on the phone: page 2 → 🚪 Doors & windows (porch D7/D9 separately, garden opening types on the R7/R8 opening, window splits), then page 3. Ideas next: show-open/closed toggle, door widths, glass types (obscured), real sash opening.
- MB Board 2 left out on purpose (Daren: reuse close options): porch 3.0 × 2.0 m with door + window and 2 Velux (P4 used), flat parapet roof with flat rooflights on the extension (lean-to used), full-height sandblasted fixed glazing each side of the living-room chimney, Matt's exact rear openings (≈1.6 m window + 2.9 m sliders; R8 is 2.4 + 3.0), kitchen run on the rear wall / island in the extension / tall units on the hall wall (fittings only, page 2). House-to-garage door is A3 (garage → utility); Matt's base drawing also had A2's kitchen-corner door.
- Daren to try v62 on the phone: 🎨 Finishes → tap walls/floors/units, check the panel scrolls into view, rebuild speed after each change, and that Save in the board bar picks the finishes up.
- Phase 2 (agreed idea): **"From photo"** materials — photo/screenshot of a brochure, 4-corner straighten, set real size (e.g. one 60 cm tile), edge blend, upload to Supabase Storage behind the family passcode; MATS-like entries referenced by id in the code. Alternatively Daren gives product names and Claude adds maker swatches to the library.
- Maybe: finishes for ceilings, splashback strip behind worktops, stair treads/rails, doors; per-colour draw calls grow with many finishes (watch the Quest); pick with the VR controller ray.
- Look at v61 on the phone and the Quest: textures/trim/fittings, frame rate in VR (with and without sun), door leaves that open the wrong way, and try a snapshot with “+ depth & lines” into an AI render tool (depth + line images as ControlNet inputs).
- Exterior is brick everywhere (dormer cheeks tile-hung); add a render/brick choice if the real house differs.
- v52 fixed the corridor-under-the-loft-stair problem (see above). Review with the architect: the front dormer is now much bigger (2.2 × 2.4–2.9 m, 2.0–2.4 m face) — planning risk on the road side.
- Supabase `save_board` (24 Nov): code check widened to `^LND-[0-9A-Z]{12,20}(-[0-9A-Z]{3,16})?$` (old `{3,6}` fit part refused 7-char fit codes since DS was added in v44).
- Maybe add an M5-style variant entered by the Bedroom 3 door with L4–L6.
- Review L5 + front dormer with the architect: dormer size (min 1.42 × 0.59 m), whether a window in the 0.5 m face is wanted, eaves/gutter detail, and whether the 1.9/1.8 m loft-conversion headroom relaxation would let it shrink further.
- Look at v48 on the phone: Velux toggles (All / Porch / Extension / Roof rooms), Sun with Velux on/off (try 21 Dec and 21 Jun, morning for porch and loft panes, afternoon for the extension), the daylight map table. Decide pane positions/sizes, the 10° extension pitch and 30° porch pitch (single constants), and whether Velux/roof-light cost belongs in the structure costs.
- Loft front-slope panes sit about 2 m up (rooms stop at y=433, ridge at y=331): high-level light, no view. Consider moving the loft rooms/knee wall or using a larger pane if the loft stays dark.
- Daylight map ignores trees/neighbours and the sun disc; could add `SUN_ENV` obstruction and a sunlight-hours view.
- Check the sun simulator on the phone (slider drag on a touch screen, compass, performance with shadows). Refine tree heights/positions if the shading looks wrong; consider a "bare winter trees" toggle.
- Confirm the grey garage-like block next to the SSE end is a neighbour's (it is modelled as a 3 m neighbour block at x −1…−7 m).
- VR: Daren to try v57 on the Quest 3S (Quest Browser → the GitHub Pages link → page 3 → Enter VR) and report what needs fixing.
- Review LO12 in 3D with the family (v58: 3.2 m open-plan office at the stair top, 4.9 m bedroom).
- H2 with a loft stair: the fire screen round the main stair top is now only the door + short pane at x 380–386; the real fire enclosure round L5/L6 needs detailing with the architect.
- Decide whether the stairwell openings should be redrawn so headroom reaches 2.0 m.
- Check FP5 and DS1 in plan and 3D (leaf look, fire facing, clearances); W10 too in the 3D walk-through (corridor, slider, WC) and confirm dimensions/fixtures look right.
- Review v42 loft stair (L4 + LO11) with the family/architect in the 3D walk-through.
- Continue defining and refining the fittings list.
- Keep this file and the section map current after each change.
