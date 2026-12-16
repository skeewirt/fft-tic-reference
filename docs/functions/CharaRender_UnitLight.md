# CharaRender_UnitLight

- **Address:** `0x1400CBB50`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `uint16_t CharaRender_UnitLight(void *block, unsigned slot, const void *light)`
- **Callers:** sub_1402705E0
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Updates a drawing slot's 40-byte light record in the HD character renderer's per-slot block (+328 + 40 x slot): its light values and a fade of the light factor toward 1.0 when the light changes.

## Behavior

- V: a slot of 16 or more is taken as slot 0 (the test at 0x1400CBB6C).
- V: record +0 a byte, +28 / +36 the light words, +2 / +4 the current and previous key, +8 / +12 / +16 / +20 the light's positions, +24 the factor (1.0 = settled; set to a tiny value when the light changes, then raised by 1 / dword_142E80194 (0.2 by default) per call).
- V: the per-slot record is at [g_CharaRenderer + 148128] + 328 + 40 x slot: +0 flag byte (from the request byte 0), +2 light id (slot + 4 x layer + 3), +4 .. +20 word copies of the request, +24 float factor (1.0 settled), +28 the two LUT floats, +36 the two LUT shorts. HdLayer_ReadUnitLightRecord reads the byte and the factor back.

## Referenced by

- Called by: [SceneUnit_BuildLightRequest](SceneUnit_BuildLightRequest.md)
- Observed behaviours: [TwentyOneUnitsNeedSixPerSlotStoresWidened](../behaviors/TwentyOneUnitsNeedSixPerSlotStoresWidened.md), [UnitLightPictures](../behaviors/UnitLightPictures.md), [UnitNegativeLightFlag](../behaviors/UnitNegativeLightFlag.md)

## Open questions

None recorded.
