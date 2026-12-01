# Job_LevelFromTotalJp

- **Address:** `0x140278D5C`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `int Job_LevelFromTotalJp(unsigned int jobIndex, unsigned short totalJp)`
- **Callers:** Unit_AwardJobJp
- **Callees:** Job_GetJpForLevel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the job level (0..8) a total JP gives: how many of the 8 GeneralJob thresholds it reaches.

## Behavior

- V: for level 1..8 counts the levels with totalJp >= Job_GetJpForLevel(jobIndex, level).
- V: with no GeneralJob row (or no nxd registry) every threshold is 0 and the answer is 8.
- V: the bound is the 8 compared with the next level at 0x140278D8C (the loop goes on while it is 8 or less): a curve of more than 9 values is never counted past level 8, and with fewer values the loop reads past the list (Job_GetJpForLevel has no bound).
- V (seen live 2026-11-30, a random battle at Zeklaus Desert): with this compare raised for a test to each job's own curve length (Squire and Chemist given 16-value curves), Squire units read Lv. 15 with '--' for the next level, a Squire at 131 JP of a curve stepping 10 JP read Lv. 13 / Next 9, and a Chemist whose total crossed 4000 got the banner 'Aria's chemist job level increased!' and read Lv. 10 / Next 492.
- V (2026-11-10): level 1 needs job_level_jp[1], 100 JP in the stock curve [0,100,200,400,700,1100,1600,2200,3000] (rows 0..19): a total below 100 gives level 0. Stock never gets there: Unit_InitJobJp gives a new unit 100 + 0..99 JP in every job (slot 49: every stock job a unit may have held 100 or more).

## State touched

- Calls: [Job_GetJpForLevel](Job_GetJpForLevel.md)

## Referenced by

- Called by: [UnitWork_PackJobLevels](UnitWork_PackJobLevels.md)
- Observed behaviours: [JobLevelsStopAtEight](../behaviors/JobLevelsStopAtEight.md), [NewUnitsGetStartingJpInEveryJob](../behaviors/NewUnitsGetStartingJpInEveryJob.md)

## Open questions

None recorded.
