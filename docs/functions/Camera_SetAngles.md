# Camera_SetAngles

- **Address:** `0x1402728E8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Camera_SetAngles(short angles[3])`
- **Callers:** EffectScript_OpSetCameraAngles
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the camera angle vector from three words.

## Behavior

- V: renderer +147564..+147572 = the words as floats, +147676..+147680 = the same as words.

## Referenced by

- Called by: [EffectCamera_Step](EffectCamera_Step.md), [EffectScript_OpSetCameraAngles](EffectScript_OpSetCameraAngles.md)
- Observed behaviours: [BattleCameraGoesThroughTheEventsView](../behaviors/BattleCameraGoesThroughTheEventsView.md)

## Notes

Name is ours (was sub_1402728E8).

## Open questions

? its other callers.
