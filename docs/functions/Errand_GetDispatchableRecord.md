# Errand_GetDispatchableRecord

- **Address:** `0x1402EE37C`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `uint8_t *Errand_GetDispatchableRecord(unsigned int saveIndex)`
- **Callers:** Errand_ConfirmDialogInput, ErrandPicker_OnStateChange
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the save record of a unit an errand may take, or null: a live, present generic unit; story characters, the leader and the units of the 0x20 kind are refused.

## Behavior

- V: returns null when the record's byte +286 is not 0, when its byte +1 is 0xFF (empty), or when bit 0x20 of its byte +4 is set.
- V: returns null when the character byte +0 is below 0x4A or is 162 or 163; otherwise returns the record.
- V (read in the callers' code): Errand_ConfirmDialogInput walks the records 0..49 with it and, when none qualifies, shows message 47138 instead of going on; ErrandPicker_OnStateChange counts the records it accepts.
- V (seen live 2026-12-13, direct calls): save index 0 (Ramza, byte 1) gave null; a recruit (byte 0x80) gave its record.
- I: byte +286 non-zero is a unit away on an errand (the party record's +359 is read the same way by the roster), and bit 0x20 of +4 the monster kind (Recruit_GenerateUnit writes the man, woman and monster kind bits into that byte).
- V: an index of 54 or more gives a null record pointer, which is then read without a test; callers pass 0..53.

## State touched

- Reads: [g_UnitSaveData](../globals/g_UnitSaveData.md)

## Referenced by

- Called by: [ErrandPicker_OnStateChange](ErrandPicker_OnStateChange.md)
- Observed behaviours: [CharacterByteRangesAndTheirReaders](../behaviors/CharacterByteRangesAndTheirReaders.md), [StoryTestBelowSeventyFourOrOneSixtyTwoAndThree](../behaviors/StoryTestBelowSeventyFourOrOneSixtyTwoAndThree.md)

## Notes

The name is ours (the database label was sub_1402EE37C).

## Open questions

None recorded.
