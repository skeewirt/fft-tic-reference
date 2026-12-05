# OpeningSpriteCellGroup

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One cell group of the opening sprites: a header followed by cell_count 8-byte cells, drawn last to first. SpriteAnim_Step reads it through the cell group set of the text language (26 groups per set).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="cell_count"></a>`0x0` | cell_count | `uint32` | V | Number of cells; 0 draws nothing. |
| <a id="texture_x"></a>`0x4` | texture_x | `uint16` | V | VRAM x of the texture page; texture page bits 0..3 are (x >> 6) & 0xF. |
| <a id="texture_y"></a>`0x6` | texture_y | `uint16` | V | VRAM y; bit 8 gives texture page bit 4 and bit 9 gives bit 11 (values from 0x200 are masked with 0x1FF for the y bit). |
| <a id="clut_x"></a>`0x8` | clut_x | `uint16` | V | Palette x; the cell's palette row times 16 is added. |
| <a id="clut_y"></a>`0xA` | clut_y | `uint16` | V | Palette row in the video memory; the palette word is (y << 6) \| ((x >> 4) & 0x3F). |
| <a id="cells"></a>`0xC` | cells | `OpeningSpriteCell[cell_count]` | V | The cells; the reader starts at the end and steps back 8 bytes per cell. |

## Behavior

- V: SpriteAnim_Step reads it (0x14038EE0D..0x14038F091).
- M: stock data has 53 distinct groups with 0..4 cells; the four language sets share 17 of their 26 slots (0..6, 14..21, 23, 24) and differ in the language text sprites (slots 7..13, 22, 25).

## Referenced by

- Read by: [SpriteAnim_Step](../functions/SpriteAnim_Step.md)

## Notes

Pool 0x1406997C0..0x140699D4C. Reached by exe.ui.opening_sprite_lists ids 48..151 (four language sets of 26 at 0x1407BF0A0 language 3, 0x1407BF170 language 0, 0x1407BF240 other, 0x1407BF310 language 2), indexed by the animation frame's cell group index.

## Open questions

None recorded.
