# StoryTestBelowSeventyFourOrOneSixtyTwoAndThree

- **Kind:** observed behaviour
- **Scope:** engine (faces, errands, roster, own skillset)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [PartyUnit_GetFaceRecord](../functions/PartyUnit_GetFaceRecord.md), [Unit_GetFaceIndex](../functions/Unit_GetFaceIndex.md), [Errand_GetDispatchableRecord](../functions/Errand_GetDispatchableRecord.md), [Errand_ConfirmDialogInput](../functions/Errand_ConfirmDialogInput.md), [UnitWork_BuildForSlot](../functions/UnitWork_BuildForSlot.md), [sub_1402C20F0](../functions/sub_1402C20F0.md), [UnitWork_ApplyJobRow](../functions/UnitWork_ApplyJobRow.md), [Unit_ListLearnedSetAbilities](../functions/Unit_ListLearnedSetAbilities.md), [Unit_IsSetAbilityLearned](../functions/Unit_IsSetAbilityLearned.md), [JobChange_PreviewScreenStep](../functions/JobChange_PreviewScreenStep.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A second story-character test, byte below 0x4A or 162 / 163, decides the face, whether an errand may take the unit, which units some roster lists skip, the dismiss line and the unit's own skillset.

## Behavior

- V: Errand_GetDispatchableRecord refuses such a unit, so an errand never takes a story character or the leader; Errand_ConfirmDialogInput shows message 47138 when no record 0..49 qualifies.
- V: UnitWork_BuildForSlot in list mode 10 lists only units that are present, not away, without a monster's command set (party record +62 is 0), in a job the tree shows, and outside this test; an unnamed roster stepping helper (sub_1402C0DB8, mode 6) skips the same units and a unit of byte 72 whose job is hidden or that is down.
- V: sub_1402C20F0 (a roster cell helper) gives a cell state of 1, or 3 for byte 72, from the slot state, and treats a unit inside the test apart.
- V: UnitWork_ApplyJobRow stores the own skillset (work +402) for such a unit; Unit_ListLearnedSetAbilities and Unit_IsSetAbilityLearned read the learned bits of a skillset equal to the unit's job skillset (+18) or to +402 from job index 0, so a story character keeps its own command's abilities in Squire's place in any job.
- V: JobChange_PreviewScreenStep picks the dismiss line: a byte up to 0x4A or 162 / 163 gives its own line (59392 + byte + 23 when the unit can be dismissed, + 97 when it cannot; 72 uses 73's lines; 162 / 163 have fixed ones; 31 a special one while variable 759 is set); any other unit one of eight random lines by its sex, or of eight for a monster.

## Open questions

None recorded.
