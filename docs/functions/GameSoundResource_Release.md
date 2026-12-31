# GameSoundResource_Release

- **Address:** `0x1401D5F34`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void GameSoundResource_Release(void *resource)`
- **Callers:** GameSoundResource_StartCue, GameSoundResource_Step, EventMusic_LoadTrack, MovieSound_LoadBank, Sound_PlayNovelSe, sub_1401D5E70, sub_1401D6704, sub_1401DFE00
- **Callees:** sub_14009B550, sub_14009B604

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Ends a sound's resource: its sound and its bank are given back.

## Behavior

- V: the sound handle at +16 is ended through the sound engine (0x143CD9B60), the bank's file handle at +8 is released, the state at +36 becomes 3.

## Referenced by

- Called by: [EventMusic_LoadTrack](EventMusic_LoadTrack.md), [GameSoundResource_StartCue](GameSoundResource_StartCue.md), [GameSoundResource_Step](GameSoundResource_Step.md), [MovieSound_LoadBank](MovieSound_LoadBank.md), [Sound_PlayNovelSe](Sound_PlayNovelSe.md)

## Notes

Was sub_1401D5F34.

## Open questions

None recorded.
