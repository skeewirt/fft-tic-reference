# GameSoundManager_ClearChannel

- **Address:** `0x1401D7760`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall GameSoundManager_ClearChannel(GameSoundManager *manager, unsigned channel)`
- **Callers:** sub_140116598, sub_1401D736C, EventMusic_LoadTrack, MovieSound_LoadBank, sub_1401D80EC, EventControl_PausedTick, Sound_PlayNovelSe, sub_1402BA96C, sub_1402BAAA8, sub_1402BAB04, sub_1402BAB30, sub_140346600
- **Callees:** sub_14009B550, sub_1401D9784

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stops and marks for release every resource on a logical channel across all five layers; for channel 8 also clears the jingle player list.

## Behavior

- V: loops five times over pointers at manager + 296 + 8*channel + 184*k (layer k, same channel index), stepping by 23 qwords (184 bytes).
- V: for each non-null resource, if its +16 SEAD handle and the global sound manager (qword_143CD9B60) exist it calls sub_14009B550 on the handle, then sets the resource state byte +36 to 4.
- V: only when channel == 8 it calls sub_1401D9784(manager + 1384), which stops/sets state for every entry of the jingle player's playing list and empties that list.

## Referenced by

- Called by: [EventMusic_LoadTrack](EventMusic_LoadTrack.md)
- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md)

## Notes

Clearing a channel touches all five layer rows; the recorded sound id at +156+4*channel is not cleared here (the caller does that).

## Open questions

None recorded.
