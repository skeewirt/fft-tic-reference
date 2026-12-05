# NxdDataRefinedVFXTextureRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 32 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_vfx_texture table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="colour_scale"></a>`0x8` | colour_scale | `float32` | V | Read in the code: Multiplies the effect sprites' colour bytes. Observed in the stock rows: 0.5 to 1, 2 distinct values. |
| <a id="depth_bias"></a>`0xC` | depth_bias | `int32` | M | Measured over every stock row: Every value is a key of nxd.DepthBias. Observed in the stock rows: 2 to 11, 5 distinct values. |
| <a id="refined_vfx_camera_control"></a>`0x10` | refined_vfx_camera_control | `int32` | V | Read in the code: A key of RefinedVFXCameraControl (table 317): the effect's camera adjustment row, applied when the effect's row is loaded (0 = no row, nothing applied). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="depth_range_scale"></a>`0x14` | depth_range_scale | `float32` | V | Read in the code: While the effect plays, scales the battle view's depth constants: s = the largest of 1.0, this value, the map row's own scale and a third scale global, times the graphics factor; the projection's far distance becomes 4096 * s and its second depth constant 2048 * s (a value below 1, such as the stock -1.0, leaves them at the map's setting). Observed in the stock rows: -1 to 2, 2 distinct values. |
| <a id="own_texture"></a>`0x18` | own_texture | `uint8` | V | Read in the code: When set (and the refined effect textures are on, dword_142E801FC), the effect's sprites on texture pages 6..8 use the effect's own texture (texture 1426 + 2 * effect) instead of the shared page. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="own_texture_wide"></a>`0x19` | own_texture_wide | `uint8` | V | Read in the code: With own_texture set, the effect's own texture page is read as a 512-pixel-wide 8-bit sheet when 1 and 256 wide when 0 (EffectNxd_SelectPageTexture stores it per page in g_RefinedVfxPageFlags; HdLayer_BuildTextures uses it as the row pitch of sheet groups 15..17); seen read as 1 live during Ifrit (effect 67). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="bilinear_filter"></a>`0x1A` | bilinear_filter | `uint8` | V | Read in the code: 1 marks the effect's draw records so their first texture (the refined effect sheets, texture slots 299..346) is sampled with bilinear filtering (D3D filter 0x14: minify and magnify linear, mip point); 0 leaves point sampling (filter 0), the art keeps hard pixels. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="colour_fade_slot"></a>`0x1B` | colour_fade_slot | `uint8` | V | Read in the code: The drawing slot that the effect's third colour track fades: a negative value (stock 255) uses the slot of the action's own target, 0..15 a fixed slot, 16 and above every unit slot 0..15. Observed in the stock rows: 127 to 255, 2 distinct values. |
| <a id="half_alpha"></a>`0x1C` | half_alpha | `uint8` | V | Read in the code: 1 switches the effect's sprites from draw mode 20 / 23 to 21 / 24, which the draw list draws with shader 1017's m_uiShaderType 1 / 2: the shader halves their alpha; seen live 2026-12-05 on Ifrit (effect 67): mode 24 with the byte set, mode 23 with it cleared. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataRefinedVFXTexture](../tables/NxdDataRefinedVFXTexture.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
