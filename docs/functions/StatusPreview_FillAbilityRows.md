# StatusPreview_FillAbilityRows

- **Address:** `0x140367768`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `int StatusPreview_FillAbilityRows(StatusPreview *rec, int16_t job, uint16_t set)`
- **Callers:** StatusPreview_Build, JobScreen_FindJobOfSkillset
- **Callees:** Party_GetUnitJobId, JobScreen_BuildAbilityTabList, AbilityRow_FillFromKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the ability rows of the Status screen's command preview with the action abilities of a command, as the job sees them, and returns how many it wrote.

## Behavior

- V: clears a frame list of 146 rows of 8 bytes (word 0 = 0, word 1 = all ones, stored from a register set to -1), then asks JobScreen_BuildAbilityTabList for the command's tab-0 (action) rows in mode 4 for `job` (the selected party unit's job when `job` is negative).
- V: for every row the builder returned: AbilityRow_FillFromKey(rec + 88 x k, {the row's ability word & 0x3FF, kind 0}), rec + 88 x k + 80 = 1 when the word has 0x1000 (learned), + 81 = 1 when it has bit 13 (read with a shift by 13).
- V: returns the builder's count; nothing bounds it against the record's 16 rows (StatusPreview), so a command that lists more than 16 actions writes past them.
- V (seen live 2026-12-03): a command listing 23 actions wrote 7 rows past the 16 and the game faulted when the Status screen's ability column was selected (the record lives on the caller's stack).
- V: its list of 146 rows of 8 bytes is at rsp + 0x40, cleared to (0, 0xFFFF) by a loop of 146 (the address formed at 0x140367795) and passed to JobScreen_BuildAbilityTabList as the 5th argument (formed at 0x1403677D5, a lea of rsp + 0x40); the loop that fills the record reads each row by index ([rsp + rbp x 8 + 0x42]), not through that address.

## State touched

- Calls: [Party_GetUnitJobId](Party_GetUnitJobId.md), [JobScreen_BuildAbilityTabList](JobScreen_BuildAbilityTabList.md), [AbilityRow_FillFromKey](AbilityRow_FillFromKey.md)

## Referenced by

- Called by: [StatusPreview_Build](StatusPreview_Build.md)

## Notes

Name is ours (was sub_140367768). The row layout is the struct StatusPreview's.

## Open questions

None recorded.
