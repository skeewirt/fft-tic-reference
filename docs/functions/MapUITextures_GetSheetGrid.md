# MapUITextures_GetSheetGrid

- **Address:** `0x1400CB45C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MapUITextures_GetSheetGrid(void *manager, int unused, float *outU, float *outV)`
- **Callers:** HdLayer_BuildTextures (0x140416F3F, 0x140417412)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the reciprocal of the map UI texture sheet's column and row counts: the factors that turn a frame index into texture coordinates.

## Behavior

- V: reads the two bytes at manager +1841 and +1861 (slot 1's copies of the RefinedBgUITexture columns sheet_column_count and sheet_row_count, 0x1400CB460, 0x1400CB467).
- V: when both are non-zero it returns 1 / columns in the first output and 1 / rows in the second (0x1400CB484, 0x1400CB48F); otherwise both are 1.0.

## Referenced by

- Observed behaviours: [MapUiTextureSheetsAreCutByTheFirstSlotsGrid](../behaviors/MapUiTextureSheetsAreCutByTheFirstSlotsGrid.md)

## Notes

Name is ours (IDB: sub_1400CB45C). HdLayer_BuildTextures multiplies the u part of a frame index by the first output and the v part by the second. The grid always comes from slot 1, whatever slot the primitive draws.

## Open questions

? why slot 1's grid is used for every slot (the stock columns hold small counts, 0 to 6).
