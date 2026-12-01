# JobMenu_ReadNextLevelJp

- **Address:** `0x1402B9044`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `int JobMenu_ReadNextLevelJp(int slot)`
- **Callers:** JobScreen_FillUnitRows (twice)
- **Callees:** Job_IdToIndex, Job_GetJpForLevel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The job screen's next-level JP of one row: the JP threshold of the next level, or a 'no next level' flag at level 8.

## Behavior

- V: the job is Job_IdToIndex of the word slot of the row table at 0x14375F800; the level is the low nibble of the dword at 0x14375F864.
- V: the compare of the level with 8 at 0x1402B9064: below 8 the answer is Job_GetJpForLevel(job, level + 1); at 8 or more it is the dword at 0x14375F86C with bit 29 set; the answer is stored at 0x14375F86C and returned.

## State touched

- Calls: [Job_IdToIndex](Job_IdToIndex.md), [Job_GetJpForLevel](Job_GetJpForLevel.md)

## Referenced by

- Observed behaviours: [JobLevelsStopAtEight](../behaviors/JobLevelsStopAtEight.md)

## Notes

Read whole in IDA (2026-11-30). JobMenu2_ReadNextLevelJp is the same code over a second set of globals.

## Open questions

None recorded.
