# HdLayer_ReadUnitLightRecord

- **Address:** `0x140415BF4`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void HdLayer_ReadUnitLightRecord(void *layer, int unitIndex, ..., int *outA, int *outB)`
- **Callers:** HdLayer_BuildTextures
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies the light record of a unit into the HD layer's unit entry; a non-zero record byte turns the light factor negative.

## Behavior

- V: reads the record at [g_CharaRenderer + 148128] + 328 + 40 x slot: the byte +0 (0x140415C41) and the float +24 (0x140415C4E). When the byte is non-zero the factor becomes minus the byte, else the record's factor is kept; the result is stored in the layer's unit entry.
- V: for the record's two light ids it looks each one up in the renderer's light table, copies the entry dword +48 into the layer entry and (when both output pointers are given) returns the entry dwords +68 and +72.
- I: this is the path that makes CharaPartsDrawParam +8 (negative_light) a negative-light switch: SceneUnit_SetFlag12C (another function) copies it into a unit flag bit, SceneUnit_BuildLightRequest passes it as request byte 0, CharaRender_UnitLight stores it as record byte +0 and this function turns it into the negative factor.

## Referenced by

- Observed behaviours: [UnitNegativeLightFlag](../behaviors/UnitNegativeLightFlag.md)

## Notes

Name is ours. Reads the HD light record +0, +2, +24; writes the layer's unit entry.

## Open questions

? what the negative factor does to the drawn colour (the shader side was not followed).
