# UnitWork_BuildFromSaveIndex

- **Address:** `0x140275C70`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 UnitWork_BuildFromSaveIndex(void *work, unsigned int saveIndex, int mode)`
- **Callers:** Battle_AddJoinedUnit, Battle_BuildRosterTeam, Battle_RebuildUnitTable, JobScreen_UpdateState, JobTree_FillJobRecords, PartyUnit_ReloadEquipment, PartyUnit_WriteBackToSave, PreviewUnit_BuildRecord, UnitWork_BuildForSlot, UnitWork_BuildFromGuestOrPartyRecord, sub_1401F3F70, sub_140217630, sub_1402FE1D0, sub_1403783F0
- **Callees:** UnitWork_BuildFromSave

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds a unit's 512-byte battle record from a party save record, by the record's number.

## Behavior

- V: keeps the mode in dword_1437414A0, where the builders it leads to read it, and calls UnitWork_BuildFromSave with the 600-byte record g_UnitSaveData + 600 * saveIndex.
- V: a number of 54 or more: nothing is built, the answer is -1.
- V (seen live 2026-12-10): with mode 1 and a buffer of its own nothing else of the game changes; the record holds the unit's Move, Jump, passive bits and equipable classes as a battle would have them.

## State touched

- Calls: [UnitWork_BuildFromSave](UnitWork_BuildFromSave.md)

## Referenced by

- Called by: [Battle_AddJoinedUnit](Battle_AddJoinedUnit.md), [Battle_BuildRosterTeam](Battle_BuildRosterTeam.md), [Battle_RebuildUnitTable](Battle_RebuildUnitTable.md), [JobScreen_UpdateState](JobScreen_UpdateState.md), [PartyUnit_ReloadEquipment](PartyUnit_ReloadEquipment.md), [PartyUnit_WriteBackToSave](PartyUnit_WriteBackToSave.md), [UnitWork_BuildForSlot](UnitWork_BuildForSlot.md), [UnitWork_BuildFromGuestOrPartyRecord](UnitWork_BuildFromGuestOrPartyRecord.md), [sub_140217630](sub_140217630.md), [sub_1402FE1D0](sub_1402FE1D0.md)

## Open questions

? what each mode changes in the builders.
