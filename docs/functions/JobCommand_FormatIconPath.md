# JobCommand_FormatIconPath

- **Address:** `0x1400FBF9C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int JobCommand_FormatIconPath(char *out, int64_t set)`
- **Callers:** sub_140109134, BUi_CommandAddonFillActionMenu
- **Callees:** JobCommandTable_GetRow, JobCommandIcon_FormatPath, AbilityIcon_FormatPath

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the icon path of command (skillset) `set`: jc_<n>_uitx of its JobCommand row's icon field, a_034 for 25 / 26, jc_000 outside 1..24.

## Behavior

- V: the row is JobCommandTable_GetRow(set) and the number its dword +4 (JobCommand-en IconId). 25 and 26 draw ability icon 34 (AbilityIcon_FormatPath); 1..24 go to JobCommandIcon_FormatPath (Icon row 16 template, job_comm/textureparts/jc_%03d_uitx); any other number, or no row, draws jc_000.
- V: the range test is `v - 1 <= 0x17` with a `jbe` at 0x1400FBFC9 (bytes 76 02) over the store of 0.
- V (data): the game ships jc_000..jc_024 (96 x 96).
- V (tested 2026-12-09): that range test is the only bound on the number; past it, numbers 227..229 drew jc_227..jc_229 as the command rows of the battle Abilities menu (BUi_CommandAddonFillActionMenu).

## State touched

- Calls: [JobCommandTable_GetRow](JobCommandTable_GetRow.md), [AbilityIcon_FormatPath](AbilityIcon_FormatPath.md)

## Referenced by

- Called by: [BUi_CommandAddonFillActionMenu](BUi_CommandAddonFillActionMenu.md)

## Notes

UICell_SetCommandIcon (job screen command cells) formats a number it is given with JobCommandIcon_FormatPath directly, without this range test.

## Open questions

None recorded.
