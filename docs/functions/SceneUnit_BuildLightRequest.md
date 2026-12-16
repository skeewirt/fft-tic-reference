# SceneUnit_BuildLightRequest

- **Address:** `0x1402705E0`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `int SceneUnit_BuildLightRequest(SceneUnit *unit, uint8_t slot)`
- **Callers:** SceneUnit_Draw
- **Callees:** CharaRender_UnitLight, sub_140261F60

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the 24-byte light request of a scene unit and hands it to CharaRender_UnitLight.

## Behavior

- V: does nothing when the renderer has no HD light block (g_CharaRenderer + 148128 is 0).
- V: request byte +0 = bit 0x40 of the unit byte +300 (the negative-light flag); words +2 and +4 = the unit's two screen coordinates (sub_140261F60) divided by 28; word +6 = the unit's byte +138; word +8 = the slot argument; qword +12 = the two LUT floats at unit +968; dword +20 = the two LUT shorts at unit +976 (written by sub_14027032C).
- V: calls CharaRender_UnitLight with the unit's byte +8 as its second argument.

## State touched

- Calls: [CharaRender_UnitLight](CharaRender_UnitLight.md)

## Referenced by

- Observed behaviours: [UnitLightPictures](../behaviors/UnitLightPictures.md), [UnitNegativeLightFlag](../behaviors/UnitNegativeLightFlag.md)

## Notes

Name is ours. Reads unit +8, +138, +300, +968, +976.

## Open questions

None recorded.
