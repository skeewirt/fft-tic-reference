# SortieConfirm_GetRow

- **Address:** `0x1400FB65C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char *SortieConfirm_GetRow(int kind, unsigned int id, ...)`
- **Callers:** SortieConfirm_Open, Deployment_Start and sub_1401F014C (kind 3, key = event variable 50, only a null test), sub_1401F0C44 (kind 3, null test only), WorldMap_TravelOrStartEvent (kind 2, result discarded at 0x14024806F)
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the SortieConfirm row (table 54) that belongs to an event or an entry of the battle that is about to start.

## Behavior

- V: kind 1 or 2: takes the EventId (table 156) row of the id and returns null unless its word +0x10 (link type) is 7; the key is that row's dword +0x14.
- V: any other kind: takes the EntryNo (table 109) row of the id; the key is its dword +0x08 (column sortie_confirm).
- V: key 0 returns null; otherwise the SortieConfirm row of the key is returned (the default row for a negative entry).
- V: the table cache (qword_143CDA3F0) is filled by the registry lookup of id 54 at 0x1400FB77B, written as the cache pointer plus 54 while the cache is still null; that is why a plain scan for the table id does not list it.
- V: with kind 3 and a key that the EntryNo table (nxd 109) does not have, the row pointer is null and the read of its dword +8 faults (no test). Seen live 2026-12-08: a scene loaded with unit entry 550 (scene variable 50; EntryNo keys stop at 511) crashed there, called for each unit by Deployment_Start from the battle frame update. Kinds 1 and 2 test the EventId row's link kind (word +16 == 7) before reading, so an event whose row has no sortie link gives null safely; an event with no EventId row at all faults the same way (the null row's word +16 is read).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_SortieConfirmTable](../globals/g_SortieConfirmTable.md)

## Referenced by

- Called by: [Deployment_BuildCarousel](Deployment_BuildCarousel.md), [Deployment_Finish](Deployment_Finish.md), [Deployment_Start](Deployment_Start.md), [SortieConfirm_Open](SortieConfirm_Open.md), [WorldMap_TravelOrStartEvent](WorldMap_TravelOrStartEvent.md)
- Observed behaviours: [SortieConfirmButtonListUsesRowZeroOnly](../behaviors/SortieConfirmButtonListUsesRowZeroOnly.md)

## Notes

Table 54 is the SortieConfirm table; its columns are named in the column list (map, base_picture, event_text, button_texts, shows_window and others).

## Open questions

? what the two callers Deployment_Start and sub_1401F014C do with the units after the null test (not read closely).
