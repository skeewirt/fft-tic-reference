# SaveData_FindByCharacter

- **Address:** `0x1402752E0`
- **Area:** [Save data](../areas/save-data.md)
- **Prototype:** `int SaveData_FindByCharacter(int character)`
- **Callers:** UnitWork_BuildFromGuestOrPartyRecord, Party_LendCharacterToGuestRecord, Party_ReturnLentCharacter
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the index of the first live save record (0..53) whose character byte equals the argument, or -1 when none does.

## Behavior

- V: walks the 54 save records of g_UnitSaveData (600 bytes each) from record 0 and stops at the first whose byte +1 is not 0xFF (the record is in use) and whose byte +0 equals the argument.
- V: returns that record's index, or -1 after record 53.
- I: because the walk starts at record 0, a character held both in a party record (0..49) and in a guest record (50..53) is found in the party record.

## State touched

- Reads: [g_UnitSaveData](../globals/g_UnitSaveData.md)

## Referenced by

- Called by: [Party_LendCharacterToGuestRecord](Party_LendCharacterToGuestRecord.md), [Party_ReturnLentCharacter](Party_ReturnLentCharacter.md)
- Observed behaviours: [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md)

## Notes

The name is ours (the database label was sub_1402752E0).

## Open questions

None recorded.
