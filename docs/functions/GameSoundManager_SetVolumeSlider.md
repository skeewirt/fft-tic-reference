# GameSoundManager_SetVolumeSlider

- **Address:** `0x1401D6E48`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall GameSoundManager_SetVolumeSlider(GameSoundManager *manager, int slider, float value)`
- **Callers:** Brightness_ApplyRow
- **Callees:** sub_14009B2E8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores one of the five user volume slider values and applies it to the matching SEAD categories on the SUserConfig layer.

## Behavior

- V: writes the value at manager + 252 + 4*slider (sliders 0..4).
- V: slider 0 -> category 0; slider 1 -> category 1; slider 2 -> categories 2 and 4; slider 3 -> category 3; slider 4 -> category 5 and also copies manager+268 to the movie player's +1504 volume.
- V: each applied category call is sub_14009B2E8(manager_qword, category, ..., "SUserConfig").

## Referenced by

- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md)

## Notes

Category ids match SeadConfigFile ctgr: 1 music, 2 se, 3 voice, 4 env, 5 UI; 0 is the default/master category slot. 'SUserConfig' is the built-in layer -3.

## Open questions

None recorded.
