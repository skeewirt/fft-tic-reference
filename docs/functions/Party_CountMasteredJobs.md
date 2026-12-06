# Party_CountMasteredJobs

- **Address:** `0x140348828`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `int Party_CountMasteredJobs(uint8_t *learnedBits)`
- **Callers:** UnitWork_StoreToSaveSlot
- **Callees:** Skillset_BuildAbilityList, Job_IdToIndex, BitReader_ReadBits

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Counts the generic jobs whose every ability is learned and returns half of that count, capped at 7.

## Behavior

- V: walks the job ids 74..93 except 74, 75 and 93; for each, the 24-entry ability list of its JobTable row's skillset (Skillset_BuildAbilityList, mask 15) and the learned bits at learnedBits + 3 x Job_IdToIndex(job).
- V: a job counts when no listed ability has its learned bit clear; the result is count / 2, at most 7.
- V: the JobTable row guard (id >= 0xAE -> no row) never fires: the loop stays below 0x5E.
- V: its only caller, UnitWork_StoreToSaveSlot, uses the result + 1 as the level of job 161 (index 21) and that level's JP as the job's total; job 161 is a blank row of nxd.Job-en that the job lists hide and no stock unit has, so in this build the count changes nothing on screen and the cap of 7 (8 levels minus 1) is never met in play.

## State touched

- Calls: [Skillset_BuildAbilityList](Skillset_BuildAbilityList.md), [Job_IdToIndex](Job_IdToIndex.md), [BitReader_ReadBits](BitReader_ReadBits.md)

## Referenced by

- Called by: [UnitWork_StoreToSaveSlot](UnitWork_StoreToSaveSlot.md)
- Observed behaviours: [SkillsetAbilityKindComesFromTheIdNotTheSlot](../behaviors/SkillsetAbilityKindComesFromTheIdNotTheSlot.md), [UnlockMaskStreamRunsIntoLearnedBitsPastIndex23](../behaviors/UnlockMaskStreamRunsIntoLearnedBitsPastIndex23.md)
- Reads tables: [JobTable](../tables/JobTable.md)

## Notes

Stock ids only, its bound is 0xAE.

## Open questions

None recorded.
