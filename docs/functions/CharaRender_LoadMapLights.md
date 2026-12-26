# CharaRender_LoadMapLights

- **Address:** `0x1400CB870`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void CharaRender_LoadMapLights(void *block, unsigned event)`
- **Callers:** CharaRenderer_Update
- **Callees:** NxdRegistry_Find, NxdTable_GetSetEntries, NxdTable_GetRowById, NxdEntry_GetRow, ScenePreview_FindEntry, ScenePreview_SlotOfIndex

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the first part of the HD character renderer's per-slot block with the depth-sort boxes and depth biases of the loaded event (EventCharaDraw rows), when the event (or a reload flag) changes. (Its old name speaks of map lights; see the correction below.)

## Behavior

- V: the second argument is not a map: CharaRenderer_Update passes dword_140782A94, the number of the loaded event script (written by EventScript_LoadCurrent), in battle states 52, 58 and 59, and -1 otherwise.
- V: when block +325 is set or block +320 differs from that number: clears the first 0x148 bytes, stores the number at +320 and, for each EventCharaDraw row of the event (table 234, reached through table 218), finds the character's drawing slot: the CharaControlId row's byte +8 of 100..103 through the word table qword_140783038 (EventScript_Run fills it with 1000 = none at each script start), any other value through ScenePreview_FindEntry and ScenePreview_SlotOfIndex.
- V: it writes a 20-byte record at block + 20 x slot: row +8, +0xA, +0xC, +0xE (the box words x_min, x_max, z_min, z_max, read unsigned; UnitSprite_DepthSort compares them with the x and z of the unit's point) and row +0x10 (depth_bias, signed). The only reader of these records is UnitSprite_DepthSort, so the first 16 x 20 bytes of the block are per-slot sprite depth-sort boxes and biases, not light sources.
- V: the reload is skipped for events 292 and 300 while EventControl +52 is set; a character that is not found yet sets block +324 = 1.
- V: block +324 is read when a unit is built: with it set, the new unit sets block +325, and the rows are filled again for the same event.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [ScenePreview_FindEntry](ScenePreview_FindEntry.md), [ScenePreview_SlotOfIndex](ScenePreview_SlotOfIndex.md)
- Reads: [g_LoadedEventNumber](../globals/g_LoadedEventNumber.md), [g_EventCharaDrawSlots](../globals/g_EventCharaDrawSlots.md)
- Writes: [EventDepthSortRecord](../structs/EventDepthSortRecord.md), [SceneSlotDrawBlock.depth_boxes](../structs/SceneSlotDrawBlock.md#depth_boxes), [SceneSlotDrawBlock.event](../structs/SceneSlotDrawBlock.md#event)

## Referenced by

- Observed behaviours: [TwentyOneUnitsNeedSixPerSlotStoresWidened](../behaviors/TwentyOneUnitsNeedSixPerSlotStoresWidened.md)

## Notes

Correction (2026-12-03): an earlier version of this sheet called the records map lights and the key a map number; both were wrong. A name that says what the function does: CharaRender_LoadEventDepthBias (proposed, not applied to the database).

## Open questions

? what block +324 means to its reader.
