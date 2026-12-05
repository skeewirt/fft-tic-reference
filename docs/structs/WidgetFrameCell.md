# WidgetFrameCell

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One 8-byte cell of a widget frame set.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="x"></a>`0x0` | x | `uint8` | V | Screen x offset, biased by 128. |
| <a id="y"></a>`0x1` | y | `uint8` | V | Screen y offset, biased by 128. |
| <a id="palette_row"></a>`0x2` | palette_row | `uint8` | V | Palette row (dword bits 16..23; (d >> 12) & 0xFF0 gives the palette offset). |
| <a id="flags"></a>`0x3` | flags | `uint8` | V | Bit 0 (dword bit 24): flip vertically; bit 1 (25): flip horizontally; bit 2 (26): 8-bit texture; bit 3 (27): keep the cell's own palette; bits 4..5 (28..29): blend mode; bit 6 (30): semi-transparent; bit 7 (31): hidden. |
| <a id="height"></a>`0x4` | height | `uint8` | V | Height. |
| <a id="width"></a>`0x5` | width | `uint8` | V | Width. |
| <a id="tex_v"></a>`0x6` | tex_v | `uint8` | V | Texture v. |
| <a id="tex_u"></a>`0x7` | tex_u | `uint8` | V | Texture u. |

## Behavior

- V: the flip bits move to flag bits 22 / 23 of the staging block, UiSprite_QueueQuad swaps the u / v ends, and UiAnim_DrawFrame adds 1 to u / v when flipped; a negative flag dword draws nothing.
- V: when the instance flag 0x20 is set, bits 28..30 come from the instance (its bits 6..7 are the blend mode, semi-transparent always on).

## Referenced by

- Read by: [UiAnim_DrawFrame](../functions/UiAnim_DrawFrame.md)

## Open questions

None recorded.
