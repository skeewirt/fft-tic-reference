# JobScreen_BuildLearnableList

- **Address:** `0x14028ACD8`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `int16_t JobScreen_BuildLearnableList(char *work_record, int ability)`
- **Callers:** AbilityRow_FillFixedOrTerrain
- **Callees:** sub_14028668C, Job_IsHiddenFromTree, Job_BuildTabAbilityList, Job_IdToIndex, BitReader_ReadBits
- **Proposed name:** Unit_FindJobOfLearnedAbility (the old name says it builds a list; it builds none)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds which of a unit's unlocked jobs taught it an ability: the first job whose list holds the ability learned, else the unit's current job.

## Behavior

- V: sub_14028668C(work record, stack list) lists the unit's unlocked jobs (up to 24 words in the stack buffer).
- V: for each job in that order, Job_BuildTabAbilityList(job, tab 16, record +6, record +18) gives the job's list (tab 16 keeps ids 1..509), and BitReader_ReadBits reads one learned bit per position from work record +162 + 3 x job index (Job_IdToIndex).
- V: it returns the first job where a position holds the ability with its bit set; when no job does, it returns the record's current job (+3).
- V: a unit whose current job (+3) is hidden from the tree (Job_IsHiddenFromTree above 0) counts every position as learned; a record whose byte +18 plus 0x50 is at most 0x2F as a byte (+18 from 176 to 223) counts the first three positions as learned and goes to the next job after them. 24 positions per job otherwise.
- V: it sets the bit reader's pointer (0x143C49BF0) and its restart flag (0x142FF3CA6) for each job and leaves them there.
- V: AbilityRow_FillFixedOrTerrain uses the answer for abilities 479, 480 and the tile's terrain ability, to fill the row's job record.

## State touched

- Calls: [sub_14028668C](sub_14028668C.md), [Job_IsHiddenFromTree](Job_IsHiddenFromTree.md), [Job_BuildTabAbilityList](Job_BuildTabAbilityList.md), [Job_IdToIndex](Job_IdToIndex.md), [BitReader_ReadBits](BitReader_ReadBits.md)

## Referenced by

- Called by: [AbilityRow_FillFixedOrTerrain](AbilityRow_FillFixedOrTerrain.md)

## Notes

Whole function read (287 bytes). The learned-bit pointer is the ptrmap site the X4 class study lists.

Correction (2026-12-05): an earlier version of this sheet called it the list behind the Learn page and said it refreshed a list gadget; the code builds no list, and its only caller fills a battle ability row.

## Open questions

None recorded.
