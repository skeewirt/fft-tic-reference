# JobAbilityPairListUsesTwoOfFourWords

- **Kind:** observed behaviour
- **Scope:** engine (job ability pair list)
- **Area:** [Job list and unlock](../areas/job-list.md)
- **Affects:** [JobAbilityPairList](../tables/JobAbilityPairList.md), [JobAbilityPairList_Init](../functions/JobAbilityPairList_Init.md), [JobScreen_BuildTabList](../functions/JobScreen_BuildTabList.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Each 8-byte row of the 146-row job ability pair list has four words, of which only the first two are ever written or read.

## Behavior

- V: JobAbilityPairList_Init writes word 0 = 0 and word 1 = 0xFFFF into each of the 146 rows and nothing else writes the list's words 2 and 3.
- V: the readers (0x14033564C, 0x1403358FC, 0x140336444, 0x1403369F8, 0x14033751C, 0x140367D24 and JobScreen_BuildTabList) read only word 0 (the job) and word 1 (the skillset or ability id); no operand lands at +4 or +6 of a row.

## Open questions

None recorded.
