# Garden page — scope and build status (steps 1–3 built in v86, 6 Dec 2026)

Garden fittings, laid out on a plan of the plot and shown in 3D/VR with the house.

## Decided (Daren, 6 Dec)
1. Plot = the existing site fence: `SITE_FENCE` in index.html (~line 2892, metres, from the survey; 1.2 m boarded fences already drawn in 3D). Garden plan uses that outline.
2. Garden is flat (no levels/retaining walls; decks still get their own height + steps).
3. Nothing existing to keep.
4. Separate garden page shown in 3D/VR with the house. Built as **page 5 – Garden** (page 4 is Lighting). Since v62 the board carries the design rather than URL codes, so garden items are saved with the board inside the fittings code (floor f = 3), not as a separate code — no Supabase change needed. If a separate garden board is wanted later, split them out then.

## Build order
1. ✅ v86 **Plot**: plan view of the `SITE_FENCE` outline with the house footprint, lawn as the base, front drive/side passages; ground plane in 3D.
2. ✅ v86 **Catalogue v1** (fixed-size items, reusing page-2 drag/rotate/snap): furniture, fire & cooking, play.
3. ✅ v86 (shapes as separate items: round/oval/rect/kidney/L ponds, straight/curved beds) **Custom-size items**: new per-item height (pergola, fences, hedges, sheds) and shapes (rect, round, oval, kidney, L) for ponds, beds, decks, paving.
4. **Planting** (next): trees/shrubs at sizes (planting vs mature), hedges as lines; use the existing sun simulator to show shade across the garden.
5. **Garden lighting**, tied into the lighting tab and the lights on/off button.

## Catalogue (first pass)
- Surfaces: lawn, decking (W/L/height, board direction, steps), patio/paving (slab size, colour), gravel, path/stepping stones, artificial grass, play bark.
- Structures: pergola (W/L/H, open slats or louvred/glass roof), gazebo, shed, summerhouse/garden office, greenhouse, log/bin/bike stores, fence panels, wall, gate, trellis, raised planter.
- Water: pond (shapes, W/L, depth, edging), water feature, hot tub, plunge pool.
- Planting: trees (small ornamental, medium, large, fruit), shrubs, hedge (length, height), flower beds (flat/raised, rect/curved), veg beds, pots, climbers.
- Furniture: dining set (4/6), bench, bistro set, outdoor corner sofa, sun loungers, parasol, swing seat, hammock.
- Fire & cooking: fire pit (round/square), chiminea, BBQ (kettle/gas), pizza oven, outdoor kitchen run.
- Play: trampoline (8/10/12/14 ft, round/rect, sunken option), swing set, climbing frame, slide, playhouse, sandpit, goal.
- Lighting: post/bollard, wall, spike spots, step lights, festoon strings.
- Practical: rotary washing line, water butt, compost bin, outdoor tap, EV charger.

## v86 notes
- Not built yet from the catalogue: deck board direction/steps choice, paving slab size, wall/gate detail, hot-tub covers, plunge-pool depth, garden lighting, EV charger, outdoor tap.
- Deck steps appear automatically on the front (long side, local +v) when a deck is 20 cm or more high.
