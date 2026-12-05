# SortieConfirm_GetRow

- **Address:** `0x1400FB65C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char *SortieConfirm_GetRow(int kind, unsigned int id, ...)`
- **Callers:** SortieConfirm_Open, sub_1401EE9B4 and sub_1401F014C (kind 3, key = event variable 50, only a null test), sub_1401F0C44 (kind 3, null test only), sub_140247E8C (kind 2, result discarded at 0x14024806F)
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the SortieConfirm row (table 54) that belongs to an event or an entry of the battle that is about to start.

## Behavior

- V: kind 1 or 2: takes the EventId (table 156) row of the id and returns null unless its word +0x10 (link type) is 7; the key is that row's dword +0x14.
- V: any other kind: takes the EntryNo (table 109) row of the id; the key is its dword +0x08 (column sortie_confirm).
- V: key 0 returns null; otherwise the SortieConfirm row of the key is returned (the default row for a negative entry).
- V: the table cache (qword_143CDA3F0) is filled by the registry lookup of id 54 at 0x1400FB77B, written as the cache pointer plus 54 while the cache is still null; that is why a plain scan for the table id does not list it.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_SortieConfirmTable](../globals/g_SortieConfirmTable.md)

## Referenced by

- Called by: [Deployment_Finish](Deployment_Finish.md), [SortieConfirm_Open](SortieConfirm_Open.md)
- Observed behaviours: [SortieConfirmButtonListUsesRowZeroOnly](../behaviors/SortieConfirmButtonListUsesRowZeroOnly.md)

## Notes

Table 54 is the SortieConfirm table; its columns are named in the column list (map, base_picture, event_text, button_texts, shows_window and others).

## Open questions

? what the two callers sub_1401EE9B4 and sub_1401F014C do with the units after the null test (not read closely).
