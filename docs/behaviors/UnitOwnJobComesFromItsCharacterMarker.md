# UnitOwnJobComesFromItsCharacterMarker

- **Kind:** observed behaviour
- **Scope:** engine (job lists, Job Tree, Change Job grid, job change screen)
- **Area:** [Job data](../areas/job-data.md)
- **Affects:** [JobList_Build](../functions/JobList_Build.md), [JobList_BuildForPartyUnit](../functions/JobList_BuildForPartyUnit.md), [Party_GetUnitJobId](../functions/Party_GetUnitJobId.md), [JobList_RecomputeAvailability](../functions/JobList_RecomputeAvailability.md), [JobChange_FillUnitEntry](../functions/JobChange_FillUnitEntry.md), [sub_1402C185C](../functions/sub_1402C185C.md), [JobMenu2_BuildJobList](../functions/JobMenu2_BuildJobList.md), [Unit_QueueJobAbilitiesToLearn](../functions/Unit_QueueJobAbilitiesToLearn.md), [JobTree_FillJobRecords](../functions/JobTree_FillJobRecords.md), [Unit_ResolvePreviewShape](../functions/Unit_ResolvePreviewShape.md), [Job_IdToIndex](../functions/Job_IdToIndex.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit's own job, the one its job list always holds first (Squire's place on the Change Job grid and the Job Tree), is not stored: each reader derives it from the unit's character marker (save record +0, party record +114). 128 / 129 (a generic man or woman) gives Squire 74, 130 (a monster) its current job, any other marker (Ramza, a story unit) is itself the job id. The job byte alone never makes a job the own job.

## Behavior

- V (IDA census 2026-12-11: functions holding both a 0x80 test and the immediate 74 within 64 bytes): the marker-to-own-job rule is repeated in JobList_Build (the list's first entry), Party_GetUnitJobId (its whole answer), JobList_RecomputeAvailability (the own job's row clears its availability flag), JobChange_FillUnitEntry (the job change screen's unit entry: the own job's icon), sub_1402C185C (a unit detail panel), JobMenu2_BuildJobList (the other job list builder) and, for job slot 0 only, Unit_QueueJobAbilitiesToLearn and the random unlocked-job pick at 0x140276B8C (a marker of 0x80 or more is Squire).
- V (code read): Party_GetUnitJobId feeds JobTree_FillJobRecords (the icon flag of each Job Tree record), StatusPreview_FillAbilityRows and two job screen lists.
- V (code read): every job below 74 shares job index 0 with Squire (Job_IdToIndex), so a unit whose own job is a story job has its level, JP and learned abilities of that job in Squire's slot, and a job that requires Squire levels requires levels in the own job.
- V (seen live 2026-12-11, a generic woman whose own job was answered as Holy Knight 5): the Level Requirements window of Knight named 'Holy Knight Lv. 2' (the requirement of job index 0, named by the own job); the Learn Abilities list of that cell listed the Holy Sword set and learned into index 0's bits.
- V (seen live 2026-12-11): a generic unit (marker 0x81) whose job byte is a story job (5) fights in it: its battle command is the job's (Holy Sword, under the header 'Holy Knight'), and a job change back to it gives it the job's best gear like any job change.
- V (code read; seen live 2026-12-11): JobTree_FillJobRecords draws a cell of a job outside 74..93, 160, 161 and 164 with Unit_ResolvePreviewShape asked with the unit's CURRENT job, not the cell's: a story unit (marker below 0x80) gets its own shape, a generic unit gets marker + 2 x (job + 38), so a woman in job 5 gets 215, a shape with no sprite (the cell drew no figure), and in another job that job's generic sprite.

## Open questions

None recorded.
