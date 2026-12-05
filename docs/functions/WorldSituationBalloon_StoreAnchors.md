# WorldSituationBalloon_StoreAnchors

- **Address:** `0x140174878`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void WorldSituationBalloon_StoreAnchors(void *board)`
- **Callers:** a vtable method (no direct caller)
- **Callees:** NxdTable_GetSetEntries, GUINode_FindPartByName, GUINode_FindDescendant, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Part of the world-map Chronicle board setup: stores the position of each balloon part the WorldSituationBalloon table names.

## Behavior

- V: for every set and row of table 286, finds the part named by +0x8 under the 'Balloon' node and stores its position (node +56) at board +3184 + 8 * (row index + 20 * set id); it reads nothing else of the row.

## State touched

- Calls: [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_WorldSituationBalloonTable](../globals/g_WorldSituationBalloonTable.md)

## Notes

A very large function (the whole Chronicle board setup); only the balloon part was read.

## Open questions

None recorded.
