# Party_ReturnLentCharacter

- **Address:** `0x140326180`
- **Area:** [Save data](../areas/save-data.md)
- **Prototype:** `bool Party_ReturnLentCharacter(int character)`
- **Callers:** EventMode_Dispatch
- **Callees:** SaveData_FindByCharacter, UnitWork_StoreToSaveSlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

After a battle that borrowed a party character as a guest, stores the battle unit with that character byte back into an ordinary party record and clears the lending flag.

## Behavior

- V: returns 0 at once when SaveData_FindByCharacter finds no live save record with the character byte (the argument register is passed on unchanged).
- V: walks the 21 battle units for one whose byte +0 equals the character and whose byte +437 is not 0xFF; for such a unit with a non-zero event unit number (+401) it empties the save record named by the unit's byte +2 (that record's +1 = 0xFF), sets the unit's +2 to 0xFF and stores it with UnitWork_StoreToSaveSlot and the guest argument 0, which gives it a party record.
- V: on the first successful store it clears bit 0x08 of the dword at 0x1437ADF48, clears the dword at 0x1437EDF50 and returns 1; when no unit qualifies it returns 0.
- V (read in the caller's code): EventMode_Dispatch calls it while bit 0x08 is set and scene variable 508 reads 0: for the events 543..547 with character 42, for 570..577 with character 30.

## State touched

- Calls: [SaveData_FindByCharacter](SaveData_FindByCharacter.md), [UnitWork_StoreToSaveSlot](UnitWork_StoreToSaveSlot.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)
- Writes: [g_UnitSaveData](../globals/g_UnitSaveData.md)

## Referenced by

- Observed behaviours: [GuestRecordsHoldOnlyStoryCharacters](../behaviors/GuestRecordsHoldOnlyStoryCharacters.md)

## Notes

The name is ours (the database label was sub_140326180).

## Open questions

None recorded.
