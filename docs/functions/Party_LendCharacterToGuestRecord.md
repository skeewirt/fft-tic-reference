# Party_LendCharacterToGuestRecord

- **Address:** `0x140326080`
- **Area:** [Save data](../areas/save-data.md)
- **Prototype:** `bool Party_LendCharacterToGuestRecord(int character)`
- **Callers:** ScenarioSetup_ApplyRecord
- **Callees:** SaveData_FindByCharacter, sub_1402751D0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the save record of a party character into a free guest record (50..53) for one battle, so the battle builds the unit as a guest; the scenario setup calls it for three story events.

## Behavior

- V: returns 0 when SaveData_FindByCharacter finds no live record with the character byte, or when no guest record is free (sub_1402751D0 asked for the guest range: the first record 50..53 whose byte +1 is 0xFF).
- V: otherwise copies the whole 600-byte record into the free guest record, writes the guest record's own index into its byte +1, marks the old record empty (byte +1 = 0xFF), sets bit 0x08 of the dword at 0x1437ADF48 and returns 1.
- V (read in the caller's code): ScenarioSetup_ApplyRecord calls it, only while scene variable 508 reads 0, for the event in variable 39: 543 lends character 42, 552 lends characters 15 and 31, 570 lends character 30; it also stores the event number in the dword at 0x1437EDF50.
- I: the lent unit then fights as a guest (a battle entry with the from-guest-record bit finds it in records 50..53); Party_ReturnLentCharacter moves it back after the battle.

## State touched

- Calls: [SaveData_FindByCharacter](SaveData_FindByCharacter.md)
- Reads: [g_UnitSaveData](../globals/g_UnitSaveData.md)
- Writes: [g_UnitSaveData](../globals/g_UnitSaveData.md)

## Referenced by

- Observed behaviours: [GuestRecordsHoldOnlyStoryCharacters](../behaviors/GuestRecordsHoldOnlyStoryCharacters.md)

## Notes

The name is ours (the database label was sub_140326080).

## Open questions

? the event 552 pair is not moved back by Party_ReturnLentCharacter's caller (EventMode_Dispatch names only the 543..547 and 570..577 events); where those two return was not found.
