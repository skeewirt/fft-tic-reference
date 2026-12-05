# MenuCtl_Entry53

- **Address:** `0x1402D1ABC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char MenuCtl_Entry53(int64_t record)`
- **Callers:** the screen dispatcher ClassicMenu_RunScreenStack (table index 53)
- **Callees:** EventVar_Write, sub_1401585A8, sub_14015845C, WorldMenu_RunTopOpenHook

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Step of the world-map road animation (table index 53): walks the segments of one road forward (opening it) or back (closing it) and writes the road's open flag in the event variables. (Its name is a placeholder from before this was read; a better one: WorldMapRoad_AnimationStep, proposed, not applied.)

## Behavior

- V: the screen is pushed by WorldMap_StartRoadAnimation (sub_1402D19C8) with the record (town a, town b, direction, 1); the road is found by WorldRoad_FindByTowns, and the page and length arrays this step walks are the road's segments from that function (page index word 0x140D4B896, segment count 0x140D4B894, in-page counter 0x140D4B8B8, per-segment lengths from 0x140D4B898), not a chain of pages.
- V: with the record's close flag (+8) set it writes event variable 556 + road (the road index, word 0x140D4B892) = 0 at the start; walking forward to the end writes 556 + road = 1 (the road is open).
- V: a forward step increments the in-page counter and, past the segment length, the segment index; stepping back past the start leaves the animation.
- V: when it is left it pops, clears mask 0x10 of the screen below's window entry, sets the redraw mask and calls WorldMenu_RunTopOpenHook.

## State touched

- Calls: [EventVar_Write](EventVar_Write.md), [WorldMenu_RunTopOpenHook](WorldMenu_RunTopOpenHook.md)

## Referenced by

- Appears in flows: [WorldMapRoadOpenOrClose](../flows/WorldMapRoadOpenOrClose.md)

## Notes

Correction (2026-12-03): an earlier sheet called this a controller of a chain of pages with no known user.

## Open questions

None recorded.
