# SceneUnitLutBlock

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The block of a scene unit object at +960..+979 that sub_14027032C fills from the CharShape row and its CharShapeShadowSize and CharShapeLUTParam rows (through CharaRender_LookupLutParams). The offsets are inside the scene unit object.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="shadow_size"></a>`0x0` | shadow_size | `float32` | V | Object +960: CharShapeShadowSize size (+8). |
| <a id="depth_sort_height_offset"></a>`0x4` | depth_sort_height_offset | `uint8` | V | Object +964: CharShape row byte +0x2D; read by UnitSprite_DepthSort. |
| <a id="dead_store"></a>`0x6` | dead_store | `uint8` | V | Object +966: CharShape row byte +0x2E; no code reads it. |
| <a id="lut_width"></a>`0x8` | lut_width | `float32` | V | Object +968: CharShapeLUTParam +8. |
| <a id="lut_height"></a>`0xC` | lut_height | `float32` | V | Object +972: CharShapeLUTParam +0xC. |
| <a id="lut_offset_x"></a>`0x10` | lut_offset_x | `int16` | V | Object +976: CharShapeLUTParam word +0x10. |
| <a id="lut_offset_y"></a>`0x12` | lut_offset_y | `int16` | V | Object +978: CharShapeLUTParam word +0x12. |

## Behavior

- V: SceneUnit_BuildLightRequest reads +968 (the two floats) and +976 (the two words) into the light request.

## Notes

Offsets are relative to object +960. Detail and evidence: the sheets sub_14027032C, CharaRender_LookupLutParams and SceneUnit_BuildLightRequest.

## Open questions

None recorded.
