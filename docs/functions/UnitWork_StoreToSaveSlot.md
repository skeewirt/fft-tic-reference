# UnitWork_StoreToSaveSlot

- **Address:** `0x140274EB8`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int UnitWork_StoreToSaveSlot(UnitWork *c, int keep)`
- **Callers:** 6 (recruit and battle-end paths)
- **Callees:** sub_1402751D0, sub_14002630C, Party_CountMasteredJobs, Job_IdToIndex(161), Job_GetJpForLevel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes a work record back into a save record: the unit's slot (a new slot for a recruit), job, flags, equipment and the per-job arrays. Returns the save slot or -1.

## Behavior

- V: chooses the save slot (`sub_1402751D0`); a guest slot 50..53 can be freed first.
- V: copies job (+3 -> A +2), marker, flags, the unlock mask (3 bytes), learned bits (66), levels (12), JP (46) and total JP (46) with a memcpy-style helper.
- V: then sets total JP of job index 21 to Job_GetJpForLevel(21, mastered jobs + 1) and its level nibble (the Onion-Knight-like rule) and clears C +286.
- V: a work +2 of 0..54 is used as the target even when that record is empty; only a record 50..53 without the guest bit is freed and moved to a free record of 0..49.
- V: the guest bit (+6 & 1) is dropped unless the character byte is below 0x80 and the second argument is not 0, or the byte is 162 or 163.
- V: record +4 = work +6 without the bits 0x05 for records 0..49, without 0x04 for 50..53; so bit 0x10 stays in the record when it was set.
- V (2026-12-26): the name goes back whole: all 64 bytes from +0x14C to the save record's +0xDC, whatever lies behind the name's end.

## State touched

- Calls: [Party_CountMasteredJobs](Party_CountMasteredJobs.md), [Job_IdToIndex](Job_IdToIndex.md), [Job_GetJpForLevel](Job_GetJpForLevel.md)

## Referenced by

- Called by: [AfterBattle_StoreUnits](AfterBattle_StoreUnits.md), [Party_JoinFlaggedUnits](Party_JoinFlaggedUnits.md), [Party_RebuildFromBattleEntry](Party_RebuildFromBattleEntry.md), [Party_ReturnLentCharacter](Party_ReturnLentCharacter.md)
- Observed behaviours: [AUnitsNameIsReadToItsEndByte](../behaviors/AUnitsNameIsReadToItsEndByte.md), [AfterBattleUnitsJoinOrStayAsGuestsByTheirFlags](../behaviors/AfterBattleUnitsJoinOrStayAsGuestsByTheirFlags.md), [CharacterByteRangesAndTheirReaders](../behaviors/CharacterByteRangesAndTheirReaders.md), [GuestRecordsHoldOnlyStoryCharacters](../behaviors/GuestRecordsHoldOnlyStoryCharacters.md), [NameNumberReaders](../behaviors/NameNumberReaders.md), [RecruitedMonsterLosesItsPassives](../behaviors/RecruitedMonsterLosesItsPassives.md)

## Notes

V: c +2 (the save index) is only read, never written, so after the call it still says where the unit came from.

## Open questions

None recorded.
