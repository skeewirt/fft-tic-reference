# JingleMap_Build

- **Address:** `0x1401D93FC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void JingleMap_Build(void *manager)`
- **Callers:** sub_1401D66EC (sound manager vtable slot 4)
- **Callees:** sub_1401D98DC, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the map from music track numbers to Jingle ids, so that a track that is a jingle plays the jingle.

## Behavior

- V: for every Jingle (table 319) id from 1 to count - 1 whose sound_enhanced is non-zero and whose SoundEnhanced row has +0x10 non-zero, inserts (SoundEnhanced +0x10 -> Jingle id) into the hash map at manager +1384 +8 (the key is hashed with 32-bit FNV-1a over its four bytes in sub_1401D98DC).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_JingleTable](../globals/g_JingleTable.md), [g_SoundEnhancedTable](../globals/g_SoundEnhancedTable.md)

## Referenced by

- Observed behaviours: [MusicTrackIndex](../behaviors/MusicTrackIndex.md)

## Notes

EventMusic_LoadTrack looks (track + 1) up in this map before it loads a music file.

## Open questions

None recorded.
