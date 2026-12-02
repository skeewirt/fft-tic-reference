# g_CharaRectSizeTable

- **Kind:** global
- **Address:** `0x140673940`
- **Type:** `uint32[16][2]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Width and height of a sprite piece by its size code, in 8-pixel units (two dwords a code): 0 1x1, 1 2x1, 2 2x2, 3 2x3, 4 3x1, 5 3x2, 6 3x3, 7 4x1, 8 4x2, 9 4x3, 10 4x4, 11 4x5, 12 5x2, 13 5x4, 14 6x6, 15 7x7. Read by CharaRender_DrawFrame, SceneUnit_DrawFrame, SceneUnit_BuildExtraPageList and EquipSprite_BuildPieces.

## Referenced by

- Described by tables: [CharaRectSizeTable](../tables/CharaRectSizeTable.md)
- Observed behaviours: [ASpriteFrameIsPiecesOfOneSheetPage](../behaviors/ASpriteFrameIsPiecesOfOneSheetPage.md)

## Open questions

None recorded.
