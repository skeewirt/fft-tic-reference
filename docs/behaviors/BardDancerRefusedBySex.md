# BardDancerRefusedBySex

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Job data](../areas/job-data.md)
- **Affects:** [Unit_AwardJobJp](../functions/Unit_AwardJobJp.md), [Recruit_GenerateUnit](../functions/Recruit_GenerateUnit.md), [Unit_InitJobJp](../functions/Unit_InitJobJp.md), [Unit_RollAbilityLearning](../functions/Unit_RollAbilityLearning.md), [Unit_QueueJobAbilitiesToLearn](../functions/Unit_QueueJobAbilitiesToLearn.md), [JobList_Build](../functions/JobList_Build.md), [JobMenu2_BuildJobList](../functions/JobMenu2_BuildJobList.md), [Unit_BuildJobUnlockMask](../functions/Unit_BuildJobUnlockMask.md), [JobTree_SetPanelRecord](../functions/JobTree_SetPanelRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Bard (job 91, index 17) is refused to units whose flag byte (+6 of a unit, +4 of a save record) has 0x40, Dancer (92, index 18) to units with 0x80; a unit with neither bit (a monster) is refused neither. The test is written out by fixed id or index in eight functions, and the job menus rely on the job list holding exactly one of the two.

## Behavior

- V (code read): refused means no JP (Unit_AwardJobJp returns -1), no starting JP or level (Recruit_GenerateUnit, Unit_InitJobJp), no abilities rolled from a crystal or queued (Unit_RollAbilityLearning, Unit_QueueJobAbilitiesToLearn), not listed (JobList_Build, JobMenu2_BuildJobList) and no unlock bit (Unit_BuildJobUnlockMask), while the job counts as level 15 toward other jobs' requirements.
- V (code read): the Job Tree places each record by its list position (JobTree_SetPanelRecord: +1 for 92 and 93) and its confirm sends panel - 1 from panel 18 on (JobTree_HandleInput), so the list must hold one of Bard and Dancer and every other stock job in order; the tree root's states 'Bard' / 'Dancer' show the one listed.
- V (code read): skillset 224 has two abilities tied to sex: 488 only for 0x40, 491 only for 0x80 (Unit_RollAbilityLearning; Skillset_BuildAbilityList keeps them by bits 0x20 / 0x10 of its mask argument).
- V (seen live 2026-11-30, the game's functions called directly, raised for a test so that Knight is refused to 0x40 and Bard is not): JP awards, starting JP, new recruits' levels, unlock masks and job lists followed it (details on the function sheets).
- V (seen live 2026-11-30, same test): with Knight left out of a woman's list her Job Tree put Archer on Knight's spot, every later job one spot early, and drew one panel with another sprite's pieces.

## Open questions

? whether Skillset_BuildAbilityList's mask bits 0x20 / 0x10 come from the sex byte at every caller.
