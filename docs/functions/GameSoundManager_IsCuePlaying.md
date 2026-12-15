# GameSoundManager_IsCuePlaying

- **Address:** `0x1401D6DB0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `char __fastcall GameSoundManager_IsCuePlaying(GameSoundManager *manager, unsigned channel, unsigned sound_id_plus_1)`
- **Callers:** sub_140183FA0, sub_1402083B4, sub_14020CC50
- **Callees:** sub_1400991DC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Checks whether the layer-0 resource on a channel is active and is playing a given common-bank sound id.

## Behavior

- V: reads manager + 296 + 8*channel (layer 0 only); a null slot, a null +16 handle or a state byte +36 not in {0,1,2} returns 0.
- V: when qword_143CD9B60 is present it reads the SEAD runtime sound object's dword +132 as the id; returns 1 when sound_id_plus_1 - 1 equals it.

## Referenced by

- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md)

## Notes

Used by UI code to avoid restarting an already-playing cue (e.g. channel 12 in sub_14020CC50 and channel 13 with id 2 in sub_1402083B4).

## Open questions

None recorded.
