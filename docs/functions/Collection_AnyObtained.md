# Collection_AnyObtained

- **Address:** `0x1401676A0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool Collection_AnyObtained(void)`
- **Callers:** sub_140162D38, sub_140163EA0 (menu entry availability)
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, SceneVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether any Collection entry has been obtained.

## Behavior

- V: returns 1 when any Collection row has a non-zero scene variable (event_var, +0xC), else 0.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [SceneVar_Read](SceneVar_Read.md)
- Reads: [g_CollectionTable](../globals/g_CollectionTable.md)

## Referenced by

- Appears in flows: [CollectionEntryToScreenLists](../flows/CollectionEntryToScreenLists.md)
- Called by: [MenuEntry_IsOffered](MenuEntry_IsOffered.md)

## Open questions

None recorded.
