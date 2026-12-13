# Unit_IsSetAbilityLearned

- **Address:** `0x1403170CC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_IsSetAbilityLearned(int unitIndex, int skillset, int slot)`
- **Callers:** Ai_ListUnitCommands, Ai_SurveyTargets, sub_140388EB4, sub_14038BF34
- **Callees:** Job_IdToIndex

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether a battle unit has learned slot `slot` of skillset `skillset`: 1 learned (or not tested), 0 not learned.

## Behavior

- V: the unit is battle record unitIndex of g_PreviewUnitTable (0x141853CE0, 512 bytes each); a set bit 0x20 at +6 returns 1 at once.
- V: the skillset picks the job group: skillsets 5..23 (the test `(skillset - 5) <= 0x12`) are the generic jobs, group skillset - 5; skillset 224 (0xE0) takes Job_IdToIndex of the unit's job byte +3; a skillset equal to the unit's byte +0x12 (its primary set) or +0x192 takes group 0; any other skillset returns 1 with no test.
- V: it returns 1 when bit 7 - slot % 8 of byte record +162 + 3 x group + slot / 8 is set, else 0 (the signed division of the slot by 8 is built with cdq; slot is not range-checked, so a slot past 23 would read the next group).
- V: eleven call sites in four functions, all AI candidate or scoring code (Ai_ListUnitCommands, Ai_SurveyTargets, sub_140388EB4, sub_14038BF34).
- V: +0x192 (402) is the unit's own command, written by UnitWork_ApplyJobRow; the rule is the same as Unit_ListLearnedSetAbilities' (seen live there, 2026-12-13).

## State touched

- Calls: [Job_IdToIndex](Job_IdToIndex.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

## Referenced by

- Called by: [Ai_ListUnitCommands](Ai_ListUnitCommands.md), [Ai_SurveyTargets](Ai_SurveyTargets.md), [sub_140388EB4](sub_140388EB4.md), [sub_14038BF34](sub_14038BF34.md)
- Observed behaviours: [AiCommandTableHolds34EntriesAUnit](../behaviors/AiCommandTableHolds34EntriesAUnit.md), [JobArrayAccessesPutTheRecordPointerInTheIndexRegister](../behaviors/JobArrayAccessesPutTheRecordPointerInTheIndexRegister.md), [LearnedAbilityBitFollowsTheSlot](../behaviors/LearnedAbilityBitFollowsTheSlot.md), [StoryCommandLearnedBitsAtJobIndexZero](../behaviors/StoryCommandLearnedBitsAtJobIndexZero.md), [StoryTestBelowSeventyFourOrOneSixtyTwoAndThree](../behaviors/StoryTestBelowSeventyFourOrOneSixtyTwoAndThree.md)

## Notes

The name is ours (the database label was sub_1403170CC).

The two set comparisons and the 0xE0 mapping choose the job group the bit is read from.

Correction (2026-12-05): an earlier version read the second argument as an ability id, said skillsets 5..23 skip the test and said the function returns 0 for a set bit; the code tests the bit for every group and returns 1 when it is set.

## Open questions

None recorded.
