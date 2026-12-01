# JobMenu2_ReadNextLevelJp

- **Address:** `0x1403928D4`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `int JobMenu2_ReadNextLevelJp(int slot)`
- **Callers:** sub_14039297C
- **Callees:** Job_IdToIndex, Job_GetJpForLevel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The second copy of JobMenu_ReadNextLevelJp: the next-level JP threshold of one job row, or a 'no next level' flag at level 8.

## Behavior

- V: the job is Job_IdToIndex of the word slot of the row table at 0x143C521A0; the level is the low nibble of the dword at 0x143C51F08.
- V: the compare of the level with 8 at 0x1403928F4: below 8 the answer is Job_GetJpForLevel(job, level + 1); at 8 or more it is the dword at 0x143C52208 with bit 29 set; the answer is stored at 0x143C52208 and returned.

## State touched

- Calls: [Job_IdToIndex](Job_IdToIndex.md), [Job_GetJpForLevel](Job_GetJpForLevel.md)

## Referenced by

- Called by: [sub_14039297C](sub_14039297C.md)
- Observed behaviours: [JobLevelsStopAtEight](../behaviors/JobLevelsStopAtEight.md)

## Notes

V: read whole in IDA (2026-11-30); was JobMenu2_ReadNextLevelJp. Same code as JobMenu_ReadNextLevelJp over a second set of globals.

## Open questions

None recorded.
