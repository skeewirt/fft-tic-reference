# GameSoundManager_IsChannelBusy

- **Address:** `0x1401D7808`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `char __fastcall GameSoundManager_IsChannelBusy(GameSoundManager *manager, unsigned channel)`
- **Callers:** SoundCue_Play, Sound_PlayNovelSe, sub_1402BAB78, EventChannel_StepTask, sub_140210AF0, sub_140346648, sub_1401E17EC, SceneColourPair_WriteVertexColours
- **Callees:** sub_1400991DC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reports whether any of the five layer slots of a logical channel currently holds a loading or playing resource.

## Behavior

- V: walks manager + 296 + 8*channel with a 184-byte step, five iterations.
- V: a slot counts as busy when it is non-null and either its +16 SEAD handle exists and sub_1400991DC(+16) is non-zero, or its state byte +36 is 0/1 (loading).
- V: returns 0 when all five slots are empty or stopped and 1 on the first busy slot.

## Referenced by

- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md)

## Notes

Because all five layers are tested, channels 13..19 are shared between effect cues (layer 0) and novel SE (layer 2).

## Open questions

None recorded.
