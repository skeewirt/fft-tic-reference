# JobLevelsStopAtEight

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Job data](../areas/job-data.md)
- **Affects:** [Job_LevelFromTotalJp](../functions/Job_LevelFromTotalJp.md), [Job_GetJpForLevel](../functions/Job_GetJpForLevel.md), [Unit_InitJobJp](../functions/Unit_InitJobJp.md), [JobRecord_FromJobId](../functions/JobRecord_FromJobId.md), [JobMenu_ReadNextLevelJp](../functions/JobMenu_ReadNextLevelJp.md), [JobMenu2_ReadNextLevelJp](../functions/JobMenu2_ReadNextLevelJp.md), [JobTreePanel_FillTexts](../functions/JobTreePanel_FillTexts.md), [UnitPanel_FillJobLine](../functions/UnitPanel_FillJobLine.md), [UIGadgetFFTOJobDetailWindow_SetJob](../functions/UIGadgetFFTOJobDetailWindow_SetJob.md), [Unit_AwardJobJp](../functions/Unit_AwardJobJp.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A job's level is the number of thresholds of its GeneralJob curve (job_level_jp) that the total JP reaches, counted for levels 1..8 only. The level itself is a nibble (0..15) in every unit record; the 8 is an immediate in each place that counts or tests it.

## Behavior

- V (code read): the 8 is compared at 0x140278D8C (the count loop), 0x140277116 (a new unit's random JP), 0x1402B9064 and 0x1403928F4 (the job menu's next threshold), 0x1400FBE2B (the job record's next-level JP) and in three panels against the record's level +0x44 (0x14029B486, 0x14029BA7C, 0x1402A75BF).
- V (code read): Job_GetJpForLevel reads job_level_jp[level] with no test against the list's count (row +12), so a longer curve is ignored past level 8 and a shorter one is read past its end.
- V (code read): what stores or packs a level keeps all four bits: Unit_AwardJobJp, the save record copy and the unlock test compare nibble by nibble with no 8; job 0xA1's level is the mastered-job count, capped at 8 apart from this.
- V (code read): the Change Job cell (component JobName of ffto_jobchange_ver03.uib) draws the level in TextJobLv (x 0, 60 wide) and the JP in TextJp (x 74): 'Lv. 15' runs into the JP text.
- V (seen live 2026-11-30, a random battle at Zeklaus Desert): with this compare raised for a test to each job's own curve length (Squire and Chemist given 16-value curves), Squire units read Lv. 15 with '--' for the next level, a Squire at 131 JP of a curve stepping 10 JP read Lv. 13 / Next 9, and a Chemist whose total crossed 4000 got the banner 'Aria's chemist job level increased!' and read Lv. 10 / Next 492.

## Open questions

? not seen: a new unit recruited with a job above level 8; a save written after such a level.
