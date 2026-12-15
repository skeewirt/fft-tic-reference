# MovieSubtitles_ReadEntry

- **Address:** `0x1401814A4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int MovieSubtitles_ReadEntry(int set, int index, void *unused, float *out)`
- **Callers:** MovieSubtitles_Step
- **Callees:** ScionLabel_Resolve, NxdTable_GetEntryByKeyIndex, NxdRegistry_Find, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads one entry of the movie subtitle table into the player's record.

## Behavior

- V: NxdTable_GetEntryByKeyIndex of UISubtitles-en (table 138) set `set`, entry `index`.
- V: out +0 f32 time = row +0xC (left at -1.0 when negative); +4 ScionFiles key and +8 line id (ScionLabel_Resolve of the label at row +0x18, when non-zero); +12 u8 = row +0x30; +16 the subtitle string (row +0x8); +24 = row +0x10; +28 = row +0x14; +32 = row +0x1C; +36 = row +0x20; +40 = row +0x24; +44 = row +0x28; +48 = row +0x2C.
- V: returns 0 only when the entry does not exist.

## State touched

- Calls: [ScionLabel_Resolve](ScionLabel_Resolve.md), [NxdTable_GetEntryByKeyIndex](NxdTable_GetEntryByKeyIndex.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_UISubtitlesTable](../globals/g_UISubtitlesTable.md)

## Referenced by

- Appears in flows: [MovieSubtitleStepPerFrame](../flows/MovieSubtitleStepPerFrame.md)
- Called by: [MovieSubtitles_Step](MovieSubtitles_Step.md)
- Observed behaviours: [MovieSoundBanks](../behaviors/MovieSoundBanks.md)

## Notes

The out record is a local copy; the player step copies the fields into its own record.

## Open questions

None recorded.
