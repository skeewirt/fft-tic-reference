# MapRow_GetById

- **Address:** `0x1400F85F4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const uint8_t *MapRow_GetById(int mapId)`
- **Callers:** SaveLoadList_FillItem (0x140186AA8 and 0x140186E89)
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the Map table (60) row of a map id.

## Behavior

- V: cache qword_143CD9FA0; the registry fetch of table 60 is at 0x1400F8617, NxdTable_GetRowById at 0x1400F862D; returns NxdEntry_GetRow's pointer (0x1400F8643 / 0x1400F865B), g_NxdDefaultRow for a negative entry, or 0.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Notes

Name is ours. The whole row pointer is returned; the callers read +8, +0x0C and +0x10 of it.

## Open questions

None recorded.
