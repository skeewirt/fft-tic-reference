# MapUiTextureSheetsAreCutByTheFirstSlotsGrid

- **Kind:** observed behaviour
- **Scope:** engine (map UI textures)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [MapUITextures_Load](../functions/MapUITextures_Load.md), [MapUITextures_GetFrameTexture](../functions/MapUITextures_GetFrameTexture.md), [MapUITextures_GetSheetGrid](../functions/MapUITextures_GetSheetGrid.md), [HdLayer_BuildTextures](../functions/HdLayer_BuildTextures.md), [MapUiTextureSlotArrays](../structs/MapUiTextureSlotArrays.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The two RefinedBgUITexture bytes after the frame counts are a sheet's column and row counts: both set means the slot is a static sheet, and the grid stored for slot 1 cuts every slot's frame index into texture coordinates.

## Behavior

- V: MapUITextures_Load copies row byte +0x10 (sheet_column_count) to manager +slot+1840 and byte +0x11 (sheet_row_count) to +slot+1860 for slots 1..19; with both non-zero and more than one frame the frame count is clamped to 1.
- V: MapUITextures_GetFrameTexture returns frame 0 for such a slot; otherwise the frame follows the slot's animated timer.
- V: MapUITextures_GetSheetGrid reads the two bytes of slot 1 (manager +1841 / +1861) and gives 1 / columns and 1 / rows; HdLayer_BuildTextures multiplies a frame index's u part by the first and its v part by the second, for whichever slot the primitive draws. With either byte zero both factors are 1.0.

## Open questions

? why slot 1's grid is used for every slot.
