# HdUnitLightRecord

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 40 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One per-slot light record of the HD character renderer, at [g_CharaRenderer + 148128] + 328 + 40 x slot (a slot of 16 or more is taken as 0). CharaRender_UnitLight writes it from the 24-byte light request that SceneUnit_BuildLightRequest builds; HdLayer_ReadUnitLightRecord reads it back.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="negative_light"></a>`0x0` | negative_light | `uint8` | V | Request byte 0, i.e. bit 0x40 of the unit's byte +300 (set from CharaPartsDrawParam negative_light). Non-zero makes the light factor minus this byte (HdLayer_ReadUnitLightRecord). |
| <a id="light_id"></a>`0x2` | light_id | `uint16` | V | Light id: slot + 4 x layer + 3. |
| <a id="request_word_4"></a>`0x4` | request_word_4 | `uint16` | V | Copy of a request word (the unit's tile x position divided by 28, I). |
| <a id="request_word_8"></a>`0x8` | request_word_8 | `uint16` | V | Copy of a request word (the tile y position divided by 28, I). |
| <a id="request_word_12"></a>`0xC` | request_word_12 | `uint16` | V | Copy of a request word. |
| <a id="request_word_16"></a>`0x10` | request_word_16 | `uint16` | V | Copy of a request word. |
| <a id="request_word_20"></a>`0x14` | request_word_20 | `uint16` | V | Copy of a request word. |
| <a id="light_factor"></a>`0x18` | light_factor | `float32` | V | Starts at 1.0 when settled; set to a tiny value when the light changes and raised back to 1.0 in steps of 0.2 (or 1 / dword_142E80194) per call. Read by HdLayer_ReadUnitLightRecord at +24 of the record. |
| <a id="lut_floats"></a>`0x1C` | lut_floats | `uint64` | V | The two CharShapeLUTParam floats (lut_width, lut_height) copied from the scene unit +968. |
| <a id="lut_shorts"></a>`0x24` | lut_shorts | `uint32` | V | The two CharShapeLUTParam words (lut_offset_x, lut_offset_y) copied from the scene unit +976. |

## Behavior

- V: the record is written by CharaRender_UnitLight and read by HdLayer_ReadUnitLightRecord (byte at 0x140415C41, factor at 0x140415C4E).

## Notes

Detail and evidence: the sheets CharaRender_UnitLight, SceneUnit_BuildLightRequest, HdLayer_ReadUnitLightRecord.

## Open questions

? the exact meaning of the four copied request words +4..+20.
