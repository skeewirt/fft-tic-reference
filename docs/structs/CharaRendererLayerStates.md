# CharaRendererLayerStates

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 336 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Fourteen 24-byte draw-layer state records of the character renderer at g_CharaRenderer + 0x24104. DrawList_Submit reads a layer's record and passes its depth fields to Gpu_SetDepthState; MapRenderer_ApplyMapRow sets layers 5 and 7 for each map.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="scaled_value"></a>`0x0` | scaled_value | `float32` | V | Written every frame by HdLayer_FrameUpdate as +4 times a factor it sets to 1.0 (0x140257C4B..0x140257C54). |
| <a id="value"></a>`0x4` | value | `float32` | V | The source of +0 (what it measures: ?). |
| <a id="depth_compare"></a>`0x10` | depth_compare | `uint32` | V | Depth compare function, the fourth argument of Gpu_SetDepthState (read at 0x1403CE4A1). Layer 7's is written by MapRenderer_ApplyMapRow (0x1400D54EA). |
| <a id="depth_test"></a>`0x14` | depth_test | `uint8` | V | Depth test on (1) or off, the second argument of Gpu_SetDepthState (read at 0x1403CE4B1). |
| <a id="depth_write"></a>`0x15` | depth_write | `uint8` | V | Depth write on (1) or off, the third argument (read at 0x1403CE4A9). Layer 7's is set from the Map variation byte +0x47: written as (byte == 0), so a non-zero byte turns depth writing off. |

## Behavior

- V: seen live in a battle: DrawList_Submit reads layer 7's depth bytes hundreds of times a second (0x1403CE4A9, 0x1403CE4B1); the access is indexed (record base + 24 x layer), so a scan for the fixed offset +0x241C1 does not find it.
- V: MapRenderer_ApplyMapRow writes 0x0101 into layer 5's and layer 7's depth test / depth write pair (0x1400D54F4, 0x1400D54D2) before it applies the variation byte +0x47.

## Notes

Detail and evidence: the sheets DrawList_Submit, MapRenderer_ApplyMapRow, Gpu_SetDepthState, HdLayer_FrameUpdate.

## Open questions

? what each of the 14 layers draws (the known ones: DepthStateRecord and DrawMode_BuildShaderTable); +0 / +4 are a depth bias; the bytes +8..+0xF and +0x16..+0x17.
