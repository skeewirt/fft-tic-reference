# ScionLabel_Resolve

- **Address:** `0x1401D9D50`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ScionLabel_Resolve(int *out, int label)`
- **Callers:** PanzerLabel_Open, MovieSubtitles_ReadEntry, sub_1401E3390, sub_1401E3438, sub_1401E34C8, sub_1401E3B90
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resolves a label key through ScionLabels and ScionFiles to a text file and a line.

## Behavior

- V: out +0 = the label key. ScionLabels row (table 170): out +4 = row +0x8 (the line id), out +8 = row +0x4 (the ScionFiles key).
- V: ScionFiles row (table 169) of that key: out +16 = its path string (+0x4).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_ScionLabelsTable](../globals/g_ScionLabelsTable.md), [g_ScionFilesTable](../globals/g_ScionFilesTable.md)

## Referenced by

- Called by: [BraveStoryVoice_OpenLine](BraveStoryVoice_OpenLine.md), [MovieSubtitles_ReadEntry](MovieSubtitles_ReadEntry.md), [PanzerLabel_Open](PanzerLabel_Open.md)
- Observed behaviours: [VoiceBankIndex](../behaviors/VoiceBankIndex.md)

## Open questions

None recorded.
