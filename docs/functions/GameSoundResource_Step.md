# GameSoundResource_Step

- **Address:** `0x1401D5FA4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void GameSoundResource_Step(void *res)`
- **Callers:** sub_1401D5EB0, sub_1401D6988
- **Callees:** sub_1400991A0, sub_140099250, sub_14009B3C8, sub_14009B550, GameSoundResource_Release, sub_1401D6080

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame step of a game sound resource: waits for its bank, starts its cue and releases it when it ends.

## Behavior

- V: the state byte at +36: 0 -> waits for the bank and registers it; 1 -> sub_1400991A0(handle +16, cue +28) starts the cue; 2 -> runs until the sound ends (state 4); 4 with the byte at +37 set -> GameSoundResource_Release (release).
- V: resource layout: +0 vtable, +8 bank resource handle, +16 SEAD runtime handle, +24 channel, +28 sound id, +32 event id, +36 state, +37 keep/release flag, +38 flag, +44/+48 volume/fade (-1.0 unset).

## State touched

- Calls: [GameSoundResource_Release](GameSoundResource_Release.md)

## Referenced by

- Called by: [GameSoundResource_OpenBank](GameSoundResource_OpenBank.md), [SoundManager_Update](SoundManager_Update.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Open questions

None recorded.
