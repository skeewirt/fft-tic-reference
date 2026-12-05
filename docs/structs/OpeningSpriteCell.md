# OpeningSpriteCell

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One 8-byte cell of an opening sprite cell group: a screen offset, a flag dword and a texture rectangle.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="x"></a>`0x0` | x | `uint8` | V | Screen x offset from the instance position, biased by 128. |
| <a id="y"></a>`0x1` | y | `uint8` | V | Screen y offset, biased by 128. |
| <a id="flags"></a>`0x2` | flags | `uint16` | V | Bits 0..3 (dword bits 16..19) the palette row, used when the instance palette (+20) is 0 or bit 27 of the dword is set. Dword bit 26: 8-bit texture; bits 28..29: blend mode; bit 30: semi-transparent; bit 27: keep the cell's own palette. Dword bits 20..25 and 31 are not read by this reader. |
| <a id="height"></a>`0x4` | height | `uint8` | V | Copied to the primitive's height. |
| <a id="width"></a>`0x5` | width | `uint8` | V | Copied to the primitive's width. |
| <a id="tex_v"></a>`0x6` | tex_v | `uint8` | V | Copied to the primitive's v. |
| <a id="tex_u"></a>`0x7` | tex_u | `uint8` | V | Copied to the primitive's u. |

## Behavior

- V: the cell is copied into a sprite primitive at +14 (height), +12 (width), +9 (v), +8 (u).

## Referenced by

- Read by: [SpriteAnim_Step](../functions/SpriteAnim_Step.md)

## Notes

The widget frame cell (WidgetFrameCell) has the same two dwords read with more bits.

## Open questions

None recorded.
