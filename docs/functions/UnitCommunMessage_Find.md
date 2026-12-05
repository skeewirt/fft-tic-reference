# UnitCommunMessage_Find

- **Address:** `0x1400F8AE8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int UnitCommunMessage_Find(int pattern)`
- **Callers:** UnitMessage_Queue
- **Callees:** UserSituation_IsMet, NxdTable_GetEntryCount, NxdTable_GetEntryByKeys2, NxdRegistry_Find, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the UnitCommunMessage row a voice pattern speaks now: the first row whose situation is met.

## Behavior

- V: walks the UnitCommunMessage (table 192) set of the pattern from index 0; the first row for which UserSituation_IsMet(+0x4) holds is returned.

## State touched

- Calls: [UserSituation_IsMet](UserSituation_IsMet.md), [NxdTable_GetEntryCount](NxdTable_GetEntryCount.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_UnitCommunMessageTable](../globals/g_UnitCommunMessageTable.md)

## Referenced by

- Called by: [UnitMessage_Queue](UnitMessage_Queue.md)

## Open questions

None recorded.
