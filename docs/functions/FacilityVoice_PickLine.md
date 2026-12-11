# FacilityVoice_PickLine

- **Address:** `0x1401D8E90`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int FacilityVoice_PickLine(..., int key, int index)`
- **Callers:** sub_1401E30EC, sub_1401E3FF4
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_1401D8B80, sub_1401D9C20, sub_1401E8AF4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rolls a facility voice line from a FacilityVoicePattern row: each entry of the row's list has a percent chance.

## Behavior

- V: the key is the third argument, table FacilityVoicePattern (nxd 203). The row string at +8 (column path) is only tested for being non-empty.
- V: the list at +0xC (column lines; address = row + the dword at +0xC) has 16-byte entries chosen by the second argument. Entry +8 is a weight clamped to 100; a global xorshift roll of 0..99 below it succeeds and the entry's dword +4 is passed to sub_1401D9C20 as the new voice entry's dword +4. The entries' two strings (+0 and +12) are not read.
- I: entry +8 is a percent chance (0..100) and entry +4 a voice or line id; what sub_1401D9C20 does with it was not followed.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Observed behaviours: [FacilityVoiceLineChance](../behaviors/FacilityVoiceLineChance.md)

## Notes

Name is ours. Reads FacilityVoicePattern +8 and +0xC (the row dword at +0xC is read at 0x1401D8F88).

## Open questions

None recorded.
