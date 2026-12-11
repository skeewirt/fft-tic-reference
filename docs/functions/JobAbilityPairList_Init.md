# JobAbilityPairList_Init

- **Address:** `0x14000E114`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `void JobAbilityPairList_Init(void)`
- **Callers:** (a startup initialiser: no direct caller)
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Startup initialiser of g_JobAbilityPairList: 146 rows set to (job 0, id 0xFFFF).

## Behavior

- V: it writes word 0 = 0 and word 1 = 0xFFFF into each of 146 rows of 8 bytes from g_JobAbilityPairList (words 2 and 3 are left as they are; the list is zero at load).
- V: the 146 rows end at +0x490, where the next object starts (referenced from 0x140256321).

## Referenced by

- Observed behaviours: [JobAbilityPairListUsesTwoOfFourWords](../behaviors/JobAbilityPairListUsesTwoOfFourWords.md)

## Notes

Name is ours (was sub_14000E114). 0xFFFF is built with an all-ones register (or edx, -1); +0x490 and 0x140256321 name where the next object starts and a reference to it, not constants of this function.

## Open questions

None recorded.
