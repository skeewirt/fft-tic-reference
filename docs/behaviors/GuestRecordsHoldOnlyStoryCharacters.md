# GuestRecordsHoldOnlyStoryCharacters

- **Kind:** observed behaviour
- **Scope:** engine (guest records 50..53)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [UnitWork_StoreToSaveSlot](../functions/UnitWork_StoreToSaveSlot.md), [Party_LendCharacterToGuestRecord](../functions/Party_LendCharacterToGuestRecord.md), [Party_ReturnLentCharacter](../functions/Party_ReturnLentCharacter.md), [ScenarioSetup_ApplyRecord](../functions/ScenarioSetup_ApplyRecord.md), [EventMode_Dispatch](../functions/EventMode_Dispatch.md), [AfterBattle_StoreUnits](../functions/AfterBattle_StoreUnits.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Only a unit whose character byte is below 0x80, or 162 / 163, can be stored in a guest record: for any other byte the guest flag is dropped when the unit is written back. Three story events lend a party character to a guest record for one battle and give it back after.

## Behavior

- V: UnitWork_StoreToSaveSlot keeps bit 0x01 of unit +6 as the guest flag only when the guest argument is set and the byte is below 0x80 or is 162 / 163; without it a unit stored in a record of 50..53 is moved to a party record.
- V: Party_LendCharacterToGuestRecord copies a character's record into a free guest record for the events 543 (byte 42), 552 (15 and 31) and 570 (30); Party_ReturnLentCharacter stores the battle unit back into a party record after the events 543..547 and 570..577.
- I: a unit with the generic byte 0x80 / 0x81 or the monster byte cannot stay a guest between battles: the after-battle pass stores it in the party or not at all.

## Open questions

None recorded.
