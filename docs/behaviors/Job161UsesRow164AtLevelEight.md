# Job161UsesRow164AtLevelEight

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Job data](../areas/job-data.md)
- **Affects:** [Unit_ApplyLevelGrowth](../functions/Unit_ApplyLevelGrowth.md), [Unit_BuildFromRecord](../functions/Unit_BuildFromRecord.md), [Unit_InitAbilitiesFromJob](../functions/Unit_InitAbilitiesFromJob.md), [Unit_LoadEquipmentAndEvade](../functions/Unit_LoadEquipmentAndEvade.md), [Unit_BuildInnateStatuses](../functions/Unit_BuildInnateStatuses.md), [Unit_ReloadFromJobRowEx](../functions/Unit_ReloadFromJobRowEx.md), [UnitWork_ApplyJobRow](../functions/UnitWork_ApplyJobRow.md), [JobScreen_FillUnitRows](../functions/JobScreen_FillUnitRows.md), [sub_14039297C](../functions/sub_14039297C.md), [StatusGlossary_Input](../functions/StatusGlossary_Input.md), [sub_140301ED8](../functions/sub_140301ED8.md), [Unit_CollectJobSkillsets](../functions/Unit_CollectJobSkillsets.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit of job 0xA1 (161) uses job row 0xA4 (164) once its level nibble for job index 21 is 8 or more: growth, job row, equipment and evade, abilities and the help text all read row 164 then. The test is written out in eleven places; no other job has such a rule.

## Behavior

- V (code read): each place compares the job byte with 0xA1, reads the job-level byte 10 (save record +0x7E, unit work +0xEE, party record +0xC7, a unit copy at 0x140D4CAFE) and keeps its low nibble, compares it with 8 and takes 0xA4 when it is not below.
- V (code read): job 0xA1's level is not counted from JP: UnitWork_StoreToSaveSlot and Job_LearnAbilityByMenu set it to half the number of mastered generic jobs (Party_CountMasteredJobs caps that at 7, plus 1; the menu path caps it at 8), with that tier's JP threshold as its total.
- V (code read): jobs 0xA1..0xA4 get no JP from battle actions or errands (Battle_AwardUnitJp, Errand_ApplyResult), and jobs 93, 161 and 164 are left out of the secondary-skillset lists (Unit_CollectJobSkillsets, Unit_CollectJobSkillsetPairs).
- V (seen live 2026-11-30, raised for a test so that a Squire at Squire level 2 or more uses row 76): two Squires at level 2 showed Arts of War and in battle had job command 7, Move 3 and max HP 49; a Squire at level 1 kept Fundaments, command 5, Move 4, max HP 43.

## Open questions

? not seen in play: a unit of job 161 (none in Chapter 1), the growth row at a level-up, the help texts.
