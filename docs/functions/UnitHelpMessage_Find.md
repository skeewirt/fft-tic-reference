# UnitHelpMessage_Find

- **Address:** `0x1400F8C0C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int UnitHelpMessage_Find(int pattern, int nameKey)`
- **Callers:** UnitHelpMessage_PickLine
- **Callees:** UserSituation_IsMet, NxdTable_GetEntryCount, NxdTable_GetEntryByKeys2, NxdRegistry_Find, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the UnitHelpMessage row a voice pattern speaks: a general row whose situation is met, or a row made for the character.

## Behavior

- V: walks the UnitHelpMessage (table 194) set of the pattern from second key 1.
- V: a row with +0x8 == 0 is taken when UserSituation_IsMet(+0x4); a row with +0x8 equal to the CharaName id is taken at once; the first hit wins.

## State touched

- Calls: [UserSituation_IsMet](UserSituation_IsMet.md), [NxdTable_GetEntryCount](NxdTable_GetEntryCount.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_UnitHelpMessageTable](../globals/g_UnitHelpMessageTable.md)

## Referenced by

- Called by: [UnitHelpMessage_PickLine](UnitHelpMessage_PickLine.md)

## Open questions

None recorded.
