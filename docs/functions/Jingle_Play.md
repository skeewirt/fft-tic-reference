# Jingle_Play

- **Address:** `0x1401D964C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void Jingle_Play(void *player, int jingle)`
- **Callers:** EventMusic_LoadTrack, sub_1400F4BCC, Battle_ShowJobLevelUp, Battle_ShowUnitLevelUp, sub_14020435C, sub_1402059AC
- **Callees:** EventSoundEntry_Append, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays a jingle: records its sound id in the playing list and starts the sound entry.

## Behavior

- V: Jingle (table 319) row of the id; records the SoundEnhanced id in the jingle list (player +88..+104) and calls EventSoundEntry_Append for it.
- V (2026-12-15): the player object is embedded at g_SoundManager+1384; its +0 field is the owner manager pointer (set by GameSoundManager_InitBanks), +8 the track-to-Jingle hash map, +88 the list allocator, +96 the list sentinel and +104 the list count. Each list node is 24 bytes with the SoundEnhanced id at +16.
- V (2026-12-15, C5.6): Jingle rows 1..10 name SoundEnhanced 169/170/194/171/173/198/196/197/172/195, i.e. music files 00019/00020/00044/00021/00023/00048/00046/00047/00022/00045 (tracks 20/21/45/22/24/49/47/48/23/46; BGMMode tab 1).

## State touched

- Calls: [EventSoundEntry_Append](EventSoundEntry_Append.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_JingleTable](../globals/g_JingleTable.md)

## Referenced by

- Called by: [BattleAct_EndStep](BattleAct_EndStep.md), [EventMusic_LoadTrack](EventMusic_LoadTrack.md)
- Observed behaviours: [MusicTrackIndex](../behaviors/MusicTrackIndex.md)

## Open questions

None recorded.
