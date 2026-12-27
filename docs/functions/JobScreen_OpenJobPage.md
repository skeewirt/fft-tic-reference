# JobScreen_OpenJobPage

- **Address:** `0x1402B9FB8`
- **Area:** [Job list and unlock](../areas/job-list.md)
- **Prototype:** `void JobScreen_OpenJobPage(uint16_t jobId, unsigned arg, bool flag)`
- **Callers:** JobScreen_UpdateState
- **Callees:** sub_14028A6E8, sub_14028A770, EquipAbilityList_FillEntry, JobChangeAddon_ResetPageList, sub_14012F000, sub_14028D8F4, sub_1402A286C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds and shows the ability page of a job on the job screen: collects the unit's ability rows for the job and fills the page lists.

## Behavior

- V: reads the current party unit (g_PartyUnits[word_141811428]); when its job (unit+36) equals jobId and it has no monster's command set (+62 <= 0) the unit's job-level word (+94) is used, otherwise -1.
- V: builds the ability list with sub_14028A6E8 (no unit data) or sub_14028A770, up to 146 entries of 8 bytes, mode 7.
- V: it calls the list addon's JobChangeAddon_ResetPageList once with the count, then for each entry EquipAbilityList_FillEntry and the page-list adder sub_14012F000.
- V: ends by selecting the first page row (sub_14028D8F4) when `flag` is set and rows exist, or clearing it (sub_1402A286C).
- I: purpose from the call pattern; only caller is JobScreen_UpdateState (0x368D4A, 0x368E85).
- V: its 146-row list is a stack frame at rsp + 0xF0 (a frame offset); the rows go to the page list through EquipAbilityList_FillEntry and JobPageList_AddRow (a growable array of 180-byte rows).
- V: the list's address is formed by four instructions, each a lea of rbp - 0x10: the clear loop (0x1402BA022), the two builder calls' arguments (0x1402BA042, 0x1402BA061) and the row loop (0x1402BA0FD); before the rows it calls JobChangeAddon_ResetPageList with the count.

## State touched

- Calls: [EquipAbilityList_FillEntry](EquipAbilityList_FillEntry.md), [JobChangeAddon_ResetPageList](JobChangeAddon_ResetPageList.md)
- Reads: [g_PartyUnits](../globals/g_PartyUnits.md)

## Referenced by

- Called by: [JobScreen_UpdateState](JobScreen_UpdateState.md)

## Open questions

Meaning of `arg` (passed through as the page/tab selector).
