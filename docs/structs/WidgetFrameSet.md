# WidgetFrameSet

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A widget animation frame set: a header and cell_count 8-byte cells (drawn last first). Same layout as the opening cell group, read with more bits by UiAnim_DrawFrame only. Four per-language tables of 142 pointers.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="cell_count"></a>`0x0` | cell_count | `uint32` | V | Number of cells. |
| <a id="texture_x"></a>`0x4` | texture_x | `uint16` | V | Texture page x. |
| <a id="texture_y"></a>`0x6` | texture_y | `uint16` | V | Texture page y. |
| <a id="clut_x"></a>`0x8` | clut_x | `uint16` | V | Palette x. |
| <a id="clut_y"></a>`0xA` | clut_y | `uint16` | V | Palette row. |
| <a id="cells"></a>`0xC` | cells | `WidgetFrameCell[cell_count]` | V | The cells. |

## Behavior

- V: UiAnim_DrawFrame (0x14034216D..0x14034219A) is the only reader of the four tables.
- V: a frame set with exactly 4 cells and the set id 41 or 42 takes the cells' x / y from two offset lists (word_14071E9A0[4], word_14071E9A8[4], relative to the instance) instead of the cell bytes.
- M: stock: 400 distinct records over the four tables (0..28 cells), none overlapping; 10 lie outside the main pool (0x14068B958, 0x1406919E8, 0x1406925E8, 0x140693058, 0x1406930D8, 0x140693218, 0x140693268, 0x140693368, 0x1406934F8, 0x140693E28).

## Referenced by

- Read by: [UiAnim_DrawFrame](../functions/UiAnim_DrawFrame.md)

## Notes

Tables: exe.ui.frame_sets lang0 0x1406935E0, lang2 0x140693E60, lang3 0x1406942D0, default 0x140694740. Pool 0x140694BB0..0x140698F0C. The widget animation scripts (123 pointers, ids 0..122, table 0x140693A50, pool 0x140698E60..0x14069943C) name a frame set id 0..141 per frame in the format of OpeningSpriteScript: 96 of 1 frame, 5 of 2, 18 of 4, 2 of 6, 2 of 10; every frame set id is used.

## Open questions

None recorded.
