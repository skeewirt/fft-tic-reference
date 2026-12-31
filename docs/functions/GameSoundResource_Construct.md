# GameSoundResource_Construct

- **Address:** `0x1401D5E2C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void *GameSoundResource_Construct(void *memory, const char *path, int channel, int number)`
- **Callers:** GameSoundResource_StartCue, EventMusic_LoadTrack, MovieSound_LoadBank, Sound_PlayNovelSe
- **Callees:** GameSoundResource_OpenBank

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes the 56-byte resource of one playing sound and opens its bank.

## Behavior

- V: sets the table, clears +8 to +38, puts -1.0 into the floats +44 and +48 and hands its arguments on to GameSoundResource_OpenBank.
- V: called for every sound: effects (GameSoundResource_StartCue), music, movies and the books' sounds. Seen live 2026-12-31: channel 8 is the music, 10 the event's, 13 to 19 the effects.

## State touched

- Calls: [GameSoundResource_OpenBank](GameSoundResource_OpenBank.md)

## Referenced by

- Called by: [EventMusic_LoadTrack](EventMusic_LoadTrack.md), [GameSoundResource_StartCue](GameSoundResource_StartCue.md), [MovieSound_LoadBank](MovieSound_LoadBank.md), [Sound_PlayNovelSe](Sound_PlayNovelSe.md)

## Notes

Was sub_1401D5E2C.

## Open questions

None recorded.
