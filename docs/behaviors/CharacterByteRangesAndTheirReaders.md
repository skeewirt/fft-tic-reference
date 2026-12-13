# CharacterByteRangesAndTheirReaders

- **Kind:** observed behaviour
- **Scope:** engine (every reader of the character byte)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Unit_ResolvePreviewShape](../functions/Unit_ResolvePreviewShape.md), [Party_GetUnitJobId](../functions/Party_GetUnitJobId.md), [PartyUnit_BuildJobRecord](../functions/PartyUnit_BuildJobRecord.md), [sub_14032AB3C](../functions/sub_14032AB3C.md), [EventMessage_Scripted](../functions/EventMessage_Scripted.md), [sub_140300768](../functions/sub_140300768.md), [sub_140300D74](../functions/sub_140300D74.md), [PartyUnit_GetFaceRecord](../functions/PartyUnit_GetFaceRecord.md), [Unit_GetFaceIndex](../functions/Unit_GetFaceIndex.md), [UnitWork_ApplyJobRow](../functions/UnitWork_ApplyJobRow.md), [Errand_GetDispatchableRecord](../functions/Errand_GetDispatchableRecord.md), [UnitWork_StoreToSaveSlot](../functions/UnitWork_StoreToSaveSlot.md), [Unit_FindByCharacter](../functions/Unit_FindByCharacter.md), [EventRef_ResolveSlot](../functions/EventRef_ResolveSlot.md), [EventRef_ResolveSlotForMessage](../functions/EventRef_ResolveSlotForMessage.md), [Recruit_GenerateUnit](../functions/Recruit_GenerateUnit.md), [Formula_88_MalboroSporesMagicHitRecruitment](../functions/Formula_88_MalboroSporesMagicHitRecruitment.md), [AfterBattle_ListBraveFaithWarnings](../functions/AfterBattle_ListBraveFaithWarnings.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The character byte is read in bands, and the bands are not the same for every reader: 1..3 is the leader; below 0x4A (1..73) a story character for the face, errand, roster and own-skillset readers; below 0x80 a story character for the own job, shape, portrait, crystal, guest-record and scene-name readers; 0x80 / 0x81 a generic man / woman; 0x82 a monster; 162 and 163 are story characters wherever a reader names them. Any other value takes each reader's default branch, which is generic-like in some readers and monster-like in others.

## Behavior

- V: shape (Unit_ResolvePreviewShape): a byte up to 0x80 other than 0x80 is the shape itself; 0x80 / 0x81 the job's generic shape; 0x82 the shape stored in the unit (+399); 162 and 163 the shapes 163 and 164; 165..169 the shape of the same number; any other byte the job + 40.
- V: portrait code (PartyUnit_BuildJobRecord, sub_14032AB3C, EventMessage_Scripted, sub_140300768, sub_140300D74): a byte below 0x80 indexes the portrait code table by itself; 0x80 / 0x81 give a code from the job and the sex; 162 and 163 the fixed codes 108 and 109; every other byte, 0x82 included, the portrait byte of its job row (+46).
- V: face (PartyUnit_GetFaceRecord, Unit_GetFaceIndex): after a few job overrides, 0x82 gives its stored monster face, 162 / 163 the faces 88 / 89, a byte below 0x4A the face table entry of that byte, and anything else (0x4A..0x7F, 0x80, 0x81, 0x83 and above) the face of its job and sex.
- V: own job (records UnitOwnJobComesFromItsCharacterMarker): 0x80 / 0x81 Squire, 0x82 the current job, every other byte the job of the same number.
- V: own skillset (UnitWork_ApplyJobRow, work +402): a byte below 0x4A, or 162 / 163, stores the skillset of the job row of the same number; any other byte stores 0.
- V: errands (Errand_GetDispatchableRecord) refuse a byte below 0x4A and 162 / 163; guest records (UnitWork_StoreToSaveSlot) keep the guest flag only for a byte below 0x80 or 162 / 163; scene references (EventRef_ResolveSlot, EventRef_ResolveSlotForMessage, Unit_FindByCharacter) name units only by 1..73, 162 and 163.
- V: Recruit_GenerateUnit makes a unit with 0x80 (kind 0), 0x81 (kind 1), 0x82 (kind 3) or 1 (kind 2, the leader with job 1 and name base 0); an invitation (Formula_88_MalboroSporesMagicHitRecruitment) works only on a target whose byte is 0x80, 0x81 or 0x82.
- V: the Brave / Faith messages (AfterBattle_ListBraveFaithWarnings, AfterBattle_ListLeavingUnits) use a row per byte only for 1..72; 162 / 163 have their own lines; every other byte (0x80 and above) a line by its value.
- M (the five stock entry files, 5,716 entries with a unit): the bytes used are 1..52, 54..56, 58..73, 82..86, 128..130, 162, 163 and 165..169 (86 values); 82..86 occur only in one entry key, five entries of job 21. Not used by any stock entry: 53, 57, 74..81, 87..127, 131..161, 164 and 170..255.
- I: a byte from 74 to 127 is a story character for the readers that test 0x80 and a generic unit for the readers that test 0x4A (face by job, errands allowed, no own skillset), so no free value below 0x80 is read the same way as a stock story character; a byte from 131 to 161 or 170 to 255 takes the monster-like portrait and shape branches and the generic-like face and errand branches.

## Open questions

? unit-adding instructions of the event scripts were not searched for the bytes they write; ? every reader that only copies the byte or compares two units' bytes through a pointer the decompiler does not tie to a unit table may be missing from this census.
