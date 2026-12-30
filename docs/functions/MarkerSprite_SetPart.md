# MarkerSprite_SetPart

- **Address:** `0x1400FD238`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MarkerSprite_SetPart(int *marker, void *node)`
- **Callers:** WorldMapTop_SetPartyMarker, MarkerSprite_Animate, WorldMapBaseList_DrawRow, ContinuousConfirm_SetMarkerTexture, ContinuousConfirm_OnMoveWait, sub_140157CD4
- **Callees:** GUINode_SetScale

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the picture of a marker's sheet for its direction and step.

## Behavior

- V: marker +0 is the direction (0 to 7, 8 = standing), the signed byte +4 the step (0 to 4).
- V: standing: part 26, and the direction in the record becomes 2.
- V: directions 0 to 4: part 5 x direction + step + 1. Directions 5 to 7: the same with direction - 3, and the node's width scale turned negative (mirrored).
- V: the parts of ramza_a_uitx.utexpt: 0 the whole sheet (312 x 520); 1 to 25 are 60 x 86 each, a column a direction (x 0, 60, 120, 180, 240), a row a step (y 0, 86, 172, 258, 344); 26 is [120, 430, 180, 516].
- V: the columns show, from the left: from behind, from the front, from the front turned to the left, from the left side, from behind turned to the left.
- V: the part number goes to node + 248.

## State touched

- Calls: [GUINode_SetScale](GUINode_SetScale.md)

## Referenced by

- Called by: [MarkerSprite_Animate](MarkerSprite_Animate.md), [WorldMapBaseList_DrawRow](WorldMapBaseList_DrawRow.md), [WorldMapTop_SetPartyMarker](WorldMapTop_SetPartyMarker.md)

## Notes

Name is ours.

## Open questions

None recorded.
