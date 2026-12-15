# GameSoundManager_StopCue

- **Address:** `0x1401D80EC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall GameSoundManager_StopCue(GameSoundManager *manager, unsigned channel, int sound_id)`
- **Callers:** sub_1400F4C54, sub_1402BA96C
- **Callees:** sub_1401D7760

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stops a channel's resource and clears its recorded sound id, either unconditionally (sound_id 0) or when the channel currently holds that id.

## Behavior

- V: if sound_id is zero, or (sound_id - 1) equals manager + 156 + 4*channel, it calls sub_1401D7760(manager, channel), which clears all five layer slots of the channel, and writes 0 to the recorded id.

## Referenced by

- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md)

## Notes

Channel 12's stop path (the event UI dispatch cue) is one of the two callers.

## Open questions

None recorded.
