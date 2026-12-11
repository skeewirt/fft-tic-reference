# BraveStoryVoice_OpenLine

- **Address:** `0x1401E3B90`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BraveStoryVoice_OpenLine(...)`
- **Callers:** sub_1402AAB9C
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByKeys2, NxdTable_GetRowById, NxdTable_GetSetEntries, NxdEntry_GetRow, ScionLabel_Resolve, PanzerText_Open, sub_1401E8AF4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks a BraveStoryVoice entry for a story message line and opens the line's text with its labels.

## Behavior

- V: picks an entry by (key, second id) of BraveStoryVoice (nxd 233) and calls ScionLabel_Resolve with the row dword +8 (column scion_labels, read as `*((_DWORD *)row + 2)`), then PanzerText_Open.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [ScionLabel_Resolve](ScionLabel_Resolve.md), [PanzerText_Open](PanzerText_Open.md)

## Referenced by

- Observed behaviours: [StoryVoiceDelayBeforeLine](../behaviors/StoryVoiceDelayBeforeLine.md)

## Notes

Name is ours.

## Open questions

None recorded.
