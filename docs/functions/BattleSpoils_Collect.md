# BattleSpoils_Collect

- **Address:** `0x1402726CC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleSpoils_Collect(uint8_t *spoils)`
- **Callers:** BattleSpoils_Award
- **Callees:** SceneVar_Read, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds up what the units of a battle give when it is won: the item list and the gil of each unit, and the level gil of the battle.

## Behavior

- V: walks the 21 battle unit records (g_PreviewUnitTable, 512 bytes each) and takes only those whose byte +437 is 1..254 (on the field).
- V: each such unit's word +404 (its entry's spoils item, byte +30), when not 0, is appended to the word list at spoils +0 (21 words at most; the rest of the list is cleared); the count goes to spoils +42.
- V: spoils +44 = the sum of 100 x byte +406 (the entry's spoils gil, byte +31) of the same units.
- V: spoils +48 = 100 x the level sum Battle_PlaceEntryUnits gathers (word_14114B0B4: the level of each placed unit whose side bits 0x30 are not 0), plus element [g_ConfigData+196] (the play mode) of the EntryNo column gil_bonus_by_mode in the row of the battle (key scene variable 50), when the list has that element; a total below 0 becomes 0.
- V: spoils +52 = 100 x (the highest of those levels, byte_140D405A2, minus the lowest level among the units built from a save record, byte +2 not 0xFF, capped at 99) when that is positive and byte_140D405A3 is 0; else 0.
- V: returns 0.
- V (2026-12-26): the count at +42 is one byte; the byte behind it is not used.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [g_ConfigData](../globals/g_ConfigData.md), [UnitWorkRecord.spoils_item](../structs/UnitWorkRecord.md#spoils_item), [UnitWorkRecord.spoils_gil](../structs/UnitWorkRecord.md#spoils_gil)

## Referenced by

- Called by: [BattleSpoils_Award](BattleSpoils_Award.md)
- Observed behaviours: [EntryUnitsCarryVictorySpoils](../behaviors/EntryUnitsCarryVictorySpoils.md)

## Notes

The EntryNo table is found once through the registry (id 109) and kept in qword_143CDA3E8, the same pointer Battle_AwardUnitJp uses for the JP percent. No direct reference to spoils +52 was found in the callers read.

## Open questions

? who reads spoils +52; ? what byte_140D405A3 marks (Battle_StatusApply writes it).
