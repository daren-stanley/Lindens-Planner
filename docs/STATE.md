# Lindens Planner — state

_Last updated: 29 Nov 2026 · app version v75_

## Current state
- Single-file app: `index.html` (~3,290 lines). Plus `.nojekyll`. No build step.
- Latest release **v75** (29 Nov): new fitting **Corner walk-in larder** (CAT key `larder`, appended last, Kitchen group, 114 × 114 × 197 cm, from Daren's DIY-kitchens WIL2-1 screenshot). Pentagon footprint: back on the top edge, side on the left edge, 60 cm returns, two doors on the 45° cut corner (assumed diagonal doors — check against the real unit). 2D `itemBody` case `larder`, 3D `fitParts` `larder` (polys), DEFCOL like `tall`, in `BODYK` for finishes. Not resizable. Tested headless (fit code round-trip, plan, 3D).
- v74 (29 Nov): **VR wrist menu in tabs** + **live sun "Now"**.
  - Tab row on every page (`XR_TABS`; `XR.page` home/sun/velux/fin/save/eye, `boards` is a sub-page of Home). `xrMenuDraw` draws the panel background only as tall as the content (`XR.ch`; ray hits below it are ignored).
  - **Home**: Ground/First/Loft (current floor lit, `xrFloorNow`), Fittings on/off (`W3.fit`, syncs the page button), 📷 Photo (kept here — not in Daren's list), current board, Load board…, Exit VR, controls hint.
  - **Sun**: as before + **Now** (`sunNow()`: today's date + UK clock time from UTC with sunPos's BST rule, `S.live`); a 20 s interval keeps it live; any manual time/date change clears live. Desktop sun panel got the same Now button; `#w3st` shows "· 29 Nov · live".
  - **Velux**: zone toggles + Daylight map. **Eye**: Standing/Seated, height, −10/Reset/+10.
  - **Finish**: entering the tab turns finishes mode on (`XR.finOwn`, off again on leaving/exit). Right-controller trigger anywhere off the menu raycasts the scene (`finHit(ray)`, split out of `finTap`; ray drawn 6 m). Panel: target title, materials (3 per row), Material's own + 20 swatches, Same on all… (`finInfo`), Back to default, Done. Highlight meshes not frustum-culled in VR. No worktop/body switch or leaf-style row in VR (tap picks the part hit).
  - **Save**: board name/version, Saved / Unsaved, Save (overwrite) and Save as new (auto-named "<board> · VR 29 Nov 16:05", `xrNewName`; `bdSave(asNew,force,{name})`). Conflict → Overwrite / Save as new / Load theirs. Needs the passcode already remembered in that browser (no keyboard in VR) — otherwise says to save once from the board bar outside VR.
  - Tested headless (IWER Quest 3, mocked Supabase): every tab drawn, Now/live, fittings toggle, controller-ray wall pick → material + colour change rebuilds in VR, Save as new, eye ±, exit. **Not yet tried on the Quest.**
- v73 (29 Nov): **VR board switcher.** Wrist menu: `Boards…` (beside Exit VR) opens a page listing Original house + every shared board (9 per page, Prev / Back / Next, refreshes the list from Supabase on open; warns in red when the current design has unsaved changes). Picking one runs `bdLoad` (or the Original-house path) with `W3.keepView`, the model rebuilds around the rig, so you stay at the same spot, facing and floor. After a rebuild in VR: `xrCull(false)` + `xrShadow(2048)`. Switches the 3D source to Your current design if a pasted link was showing. Tested headless (menu drawn, board load rebuilds, position kept); **not yet tried on the Quest**.
- v72 (29 Nov): **flicker fix** (Daren: Velux panes and stair/wall junctions flickering). Cause: every material is DoubleSide, so faces touching back to back (tread/stringer ends against walls, Velux glass ends against the roof reveal, R11 kerb inside the deck) z-fought, and outlines fought their own faces. `w3Build`: buckets carry `po` (1 = wall/slab/roof source, 2 = everything else); materials get polygonOffset (walls/roof 1/1, others 2/6, glass 4/16) so lines always win and walls/roofs win ties. R11 kerbs now sit on the deck, glass inset 0.5 cm under the kerb top. Not seen headless (swiftshader shows no fight) — **Daren to confirm on the phone/Quest**. If any remains: cull touching faces in `w3Build` instead.
- v71 (29 Nov): R8/R11 extension panes now **180 × 50 cm** (long edge along the rear wall, top edge 12 cm from the house), spaced evenly across the 6.48 m inside width (centres x 212 / 488, ~96 cm gaps). R7/R9/R10 unchanged.
- v70 (29 Nov): **R8 Velux turned + new R11 flat roof.**
  - R8: the two extension Velux panes (98 × 78 cm then; 180 × 50 from v71) now lie long edge along the rear wall, top edge 12 cm from the house wall (were long edge down the slope, mid-roof). `extTop(c)`; R7/R9/R10 unchanged.
  - **R11** (appended) = R8 with a flat roof: deck top `EXT_FLAT` 262 cm, two flat rooflights in the same spots on 15 cm kerbs (glass on top, zone `e`), master full-height sill raise 13 cm (was 41 over the lean-to). `extFlat(c)`; R11 added to rules, kitchen options, costs (4.2), notes.
  - Plaster skin on the house wall above the goalpost inside the extension (it rendered as brick, all R7–R11).
  - Tested headless: 4 boards × R7–R11 build (no errors/NaN), outside + inside views of R8/R11.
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
| ~2410 | sun simulator; daylight map; `w3VxUI` |
| ~2555 | VR (`XR`, `xrInit`, `xrFrame`, wrist menu) |
| 2680 | snapshot (`SHOT`, `SNAPQ` shaders, `w3Snap`, strip) |
| 2771 | `w3Tex` textures (v62 lazy library) |
| 2858 | finishes (`FINC`, `finTap`, `finSetOn`, `finHL`, `finPanel`) |
| 2970 | `w3Build` (scene dispose, `surf`, `EXT`, UVs `tri`, `userData.src`), walk/collision, frame loop, `w3Start` |
| 3161 | shared boards (Supabase), then `init` |

## 3D detail — status
- Done in v61: textures, trim, better fittings, snapshot quality pass (see above). Left from the plan: (5) glTF furniture models (needs GLTFLoader + asset files in the repo) — only if the built-in models aren't enough.
- Budgets: Quest 3S browser ~150–200 draw calls, ~300k triangles at 72 Hz (shadows count twice). v61 is ~20k tris, ~130 meshes; if VR stutters, first merge colours per material (fewer buckets) or drop outlines in VR.

## VR — still to do
- Daren to try v74 on the Quest: tabs readable/reachable, Finish tab pointing (ray length, picking far walls), Save from VR (passcode must be remembered on the Quest browser first), Sun → Now.
- Daren to retest v69 on the Quest: wrist menu on the left controller (Y toggles), Exit VR, Standing/Seated heights and the eye-height readout, walking into walls.
- First real-headset test (v57, partly done 29 Nov): menu position/tilt on the wrist (`XR.menu` position 0,0.1,-0.02, rotation.x −0.55), walk speed, comfort on stairs, frame rate with sun shadows (drop to 1024 / `PCFShadowMap` if it stutters).
- Maybe later: teleport, controller models, passthrough tabletop model.

## Next steps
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
