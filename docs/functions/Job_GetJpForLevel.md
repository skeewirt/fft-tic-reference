# Job_GetJpForLevel

- **Address:** `0x1402CC008`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `unsigned __int16 Job_GetJpForLevel(unsigned int jobIndex, int level)`
- **Callers:** Job_LevelFromTotalJp, Unit_InitJobJp, JobRecord_FromJobId, JobMenu_ReadNextLevelJp, JobMenu2_ReadNextLevelJp, UnitWork_StoreToSaveSlot, Job_LearnAbilityByMenu
- **Callees:** sub_1403D325C, sub_1403D3AE8, sub_1403D2FD8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns job_level_jp[level] of the GeneralJob row (table 189, cache qword_143CD9F00): u16 at row-data + 4 * level where the list offset is the dword at row +8.

## Behavior

- V (read live 2026-11-30): the row's list header is the offset (from the row) at +8 and the count at +12 (9 in every stock row); the element is read with no test against the count: element 9 of a stock row (past the list) read 0.
- V: 8 callers: Job_LevelFromTotalJp, Unit_InitJobJp (twice), JobRecord_FromJobId, JobMenu_ReadNextLevelJp, JobMenu2_ReadNextLevelJp, UnitWork_StoreToSaveSlot and Job_LearnAbilityByMenu (the last two for job 0xA1, whose level comes from the mastered-job count capped at 8).
- V: decompiled; the 9-element lists are [0,100,200,400,700,1100,1600,2200,3000].

## Referenced by

- Called by: [JobMenu2_ReadNextLevelJp](JobMenu2_ReadNextLevelJp.md), [JobMenu_ReadNextLevelJp](JobMenu_ReadNextLevelJp.md), [Job_LevelFromTotalJp](Job_LevelFromTotalJp.md), [UnitWork_StoreToSaveSlot](UnitWork_StoreToSaveSlot.md), [Unit_InitJobJp](Unit_InitJobJp.md)
- Observed behaviours: [JobLevelsStopAtEight](../behaviors/JobLevelsStopAtEight.md)
- Reads tables: [NxdDataGeneralJob](../tables/NxdDataGeneralJob.md)

## Notes

Also known as GeneralJobTable_GetExpForLevel (earlier sheet name).

## Open questions

None recorded.
