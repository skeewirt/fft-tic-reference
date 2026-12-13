# UnitWork_ApplyJobRow

- **Address:** `0x140276C64`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `uint8_t UnitWork_ApplyJobRow(uint8_t *work, void *growthTweaks)`
- **Callers:** UnitWork_BuildFromSave, UnitWork_BuildPreview, UnitWork_InitFromSpawnRecord
- **Callees:** sub_14002630C (block copy), sub_1401EA910

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies a unit's JobTable row into its work record: skillset, innate abilities, equipment flags, growth pairs, Move/Jump, status groups, elemental groups and the three trailing bytes. Run after the save fields are copied in.

## Behavior

- V: the job row: job 0xA1 (161) reads row 164 (0xA4) instead when the low nibble of the job-level byte 10 (job index 21) is 8 or more, tested after a compare of the job byte with 0xA1; the 8 here is r10b, which also holds the 8-byte copy size (0x140276CB3); the paths meet at 0x140276CD5 and rdi = row x 49 before the table base is added at 0x140276CE0.
- V (seen live 2026-11-30, raised for a test so that a Squire at Squire level 2 or more uses row 76): two Squires at level 2 showed Arts of War and in battle had job command 7, Move 3 and max HP 49; a Squire at level 1 kept Fundaments, command 5, Move 4, max HP 43.
- V: the row is JobTable + 49 * work[3] (job id); job 161 uses row 164 when the low nibble at work+238 (level of job index 21) is 8 or more.
- V: row byte 0 (skillset id) goes to +18; bytes 1..8 (four u16 innate ability ids) to +10; bytes 9..13 (equipment bit field) to +82; bytes 14..23 (growth C/M pairs) to +138.
- V: after the growth copy, sub_1401EA910 may add small amounts to the HP and SP pairs (+138, +139, +142, +143, each capped at 254) from the optional tweak tables in the second argument, indexed by a byte of a global record (I: a difficulty or new-game-plus setting).
- V: byte 24 (Move) goes to +66; byte 25 bits 0..6 (Jump) to +67 and bit 7 sets or clears bit 0x40 of +81, the unit that blocks its allies in move ranges (see the behaviour UnitThatBlocksItsAlliesInMoveRanges).
- V: bytes 27..31, 32..36 and 37..41 (three status bit fields) go to +87 (innate_status_a: statuses the unit always has; Status_FilterPendingSets never removes them), +92 (innate_status_b: immunities; Status_FilterPendingSets drops them from every add) and +97 (status_effective: the statuses it starts with); when bit 2 of work+5 and either of bits 0 and 3 of work+6 are set, the +92 group is OR-ed with two bit fields from a global record (I).
- V: bytes 42..45 (four element masks, bits as ElementBits) go to +118..+121, which Formula_ElementAffinity reads as absorb, null, half and weak; +122 is cleared.
- V: bytes 46, 47 and 48 are copied to +399, +400 and +398. For marker byte 130, Unit_ResolvePreviewShape returns work+399 as the sprite shape and work+400 as the palette byte, so row byte 46 is the shape id and 47 the palette for such units. Byte 48 lands in +398, which damage formulas for dragon-type units read (I: species or family).
- V: separately, work+402 gets the skillset id of the row indexed by marker byte work[0] when that byte is below 0x4A (special characters), or is 162 or 163; otherwise 0.
- V: +402 is the unit's own command: Unit_ListLearnedSetAbilities and Unit_IsSetAbilityLearned read a set outside the generic jobs' (5..23) and 224 from job index 0 when it equals +18 or +402, and count every place of any other such set as learned (seen live 2026-12-13: a generic-byte unit with set 29 as its second command and +402 = 0 listed every Holy Sword ability).
- V: the three trailing bytes are zero in the stock generic rows and in rows 160 and 161 read from the running game.

## State touched

- Calls: [sub_1401EA910](sub_1401EA910.md)

## Referenced by

- Called by: [UnitWork_BuildFromSave](UnitWork_BuildFromSave.md), [UnitWork_BuildPreview](UnitWork_BuildPreview.md), [UnitWork_InitFromSpawnRecord](UnitWork_InitFromSpawnRecord.md)
- Observed behaviours: [CharacterByteRangesAndTheirReaders](../behaviors/CharacterByteRangesAndTheirReaders.md), [EntryGrowthBonusesByPlayMode](../behaviors/EntryGrowthBonusesByPlayMode.md), [Job161UsesRow164AtLevelEight](../behaviors/Job161UsesRow164AtLevelEight.md), [JobRowByteFortyEightIsCopiedToTheUnitAtBuild](../behaviors/JobRowByteFortyEightIsCopiedToTheUnitAtBuild.md), [SkillsetIdsPastTheByte](../behaviors/SkillsetIdsPastTheByte.md), [SpriteNumberStoreWidths](../behaviors/SpriteNumberStoreWidths.md), [StoryCommandLearnedBitsAtJobIndexZero](../behaviors/StoryCommandLearnedBitsAtJobIndexZero.md), [StoryTestBelowSeventyFourOrOneSixtyTwoAndThree](../behaviors/StoryTestBelowSeventyFourOrOneSixtyTwoAndThree.md), [UnitThatBlocksItsAlliesInMoveRanges](../behaviors/UnitThatBlocksItsAlliesInMoveRanges.md)

## Notes

Same copy pattern appears in two reload paths (sub_140278688, sub_1402788EC). Job 94 is the stock example of a non-zero byte 46. Status and element groups are zero in all stock generic rows; their meaning comes from the readers (Status_FilterPendingSets, Formula_ElementAffinity) and the monster rows.

## Open questions

Whether byte 48 is a species id.
