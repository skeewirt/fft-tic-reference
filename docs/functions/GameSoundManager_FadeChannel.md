# GameSoundManager_FadeChannel

- **Address:** `0x1401D6F2C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void __fastcall GameSoundManager_FadeChannel(GameSoundManager *manager, unsigned channel, float volume, float fade)`
- **Callers:** EventChannel_StepTask, sub_140210AF0, sub_140346648, sub_1402BAB78
- **Callees:** sub_1401D6080

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies a volume/fade pair to every resource on all five layers of a logical channel and pushes the values to the SEAD runtime voices.

## Behavior

- V: walks the same five slots at manager + 296 + 8*channel stepping 184 bytes.
- V: for each non-null resource it writes the first float to +44 and the second float to +48; when the resource's +28 sound id is 656 it also sets byte +38 to 1, then calls sub_1401D6080(resource, channel, ...) to apply the parameters to the runtime voice.

## Referenced by

- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md)

## Notes

Callers pass fade 0.0 to silence/stop effect cues (channel 12 and 13..19) and channel 8 for music transitions.

## Open questions

None recorded.
