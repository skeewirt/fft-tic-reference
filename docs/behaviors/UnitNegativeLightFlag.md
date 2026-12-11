# UnitNegativeLightFlag

- **Kind:** observed behaviour
- **Scope:** engine (unit lighting)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [SceneUnit_SetFlag12C](../functions/SceneUnit_SetFlag12C.md), [SceneUnit_BuildLightRequest](../functions/SceneUnit_BuildLightRequest.md), [CharaRender_UnitLight](../functions/CharaRender_UnitLight.md), [HdLayer_ReadUnitLightRecord](../functions/HdLayer_ReadUnitLightRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A CharaPartsDrawParam row can make a unit's light negative: the flag travels from the table to the HD light factor.

## Behavior

- V: SceneUnit_SetFlag12C (opcode 0xA9 body) copies bit 0 of the row's byte +8 (negative_light) into bit 0x40 of the unit byte +300.
- V: SceneUnit_BuildLightRequest passes that bit as request byte 0; CharaRender_UnitLight stores it as the HD light record byte +0.
- V: HdLayer_ReadUnitLightRecord sets the record's light factor to minus that byte when it is non-zero.
- ?: what a negative factor does in the shader.

## Open questions

? the shader side.
