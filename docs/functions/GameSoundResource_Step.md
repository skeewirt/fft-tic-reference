# GameSoundResource_Step

- **Address:** `0x1401D5FA4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void GameSoundResource_Step(void *res)`
- **Callers:** sub_1401D5EB0, sub_1401D6988
- **Callees:** sub_1400991A0, sub_140099250, sub_14009B3C8, sub_14009B550, sub_1401D5F34, sub_1401D6080

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame step of a game sound resource: waits for its bank, starts its cue and releases it when it ends.

## Behavior

- V: the state byte at +36: 0 -> waits for the bank and registers it; 1 -> sub_1400991A0(handle +16, cue +28) starts the cue; 2 -> runs until the sound ends (state 4); 4 with the byte at +37 set -> sub_1401D5F34 (release).

## Referenced by

- Called by: [SoundManager_Update](SoundManager_Update.md)

## Open questions

None recorded.
