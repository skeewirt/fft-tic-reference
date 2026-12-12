# JobMenu2_BuildJobList

- **Address:** `0x14039250C`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `int JobMenu2_BuildJobList(void)`
- **Callers:** sub_14039297C
- **Callees:** Job_IsHiddenFromTree, sub_14039EA0C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the job list of the unit qword_141D3B778 points at into word_143C521A0 (ended by -1) for the job menu whose rows sub_14039297C fills: its own job first, then each unlocked job.

## Behavior

- V: entry 0 = the unit's job: marker +114 of 0x80 / 0x81 gives 74, 0x82 the job word at +36.
- V: a job hidden from the tree (Job_IsHiddenFromTree) or marker 0x82: the list is that one entry.
- V: i = 1..21: id i + 74 below 20, else i + 140; listed when the unlock bit read by sub_14039EA0C (from +120) is set; Bard (91) is left out when +112 has 0x40 and Dancer (92) when +112 is negative (0x1403925BB, 0x1403925C6).
- V: returns the count.

## State touched

- Calls: [Job_IsHiddenFromTree](Job_IsHiddenFromTree.md)

## Referenced by

- Observed behaviours: [BardDancerRefusedBySex](../behaviors/BardDancerRefusedBySex.md), [UnitOwnJobComesFromItsCharacterMarker](../behaviors/UnitOwnJobComesFromItsCharacterMarker.md)

## Notes

Source: decompile, 2026-11-30 (was sub_14039250C). The same filter as JobList_Build, over another copy of the unit.

## Open questions

? which screen this menu is (sub_14039297C fills its rows' help texts).
