# MapUiTextureSlotArrays

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The per-slot arrays of the map UI texture manager (20 slots, object at g_CharaRenderer +148104): the frame timer, frame count, speed and sheet grid loaded from RefinedBgUITexture rows.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="frame_timer"></a>`0x640` | frame_timer | `float[20]` | V | Frame timer per slot (0 at load); CharaRenderer_Update adds delta x the slot's speed each frame (0x1400D4DA6, 0x1400D4DBE). |  |
| <a id="frame_count"></a>`0x690` | frame_count | `int32[20]` | V | Wrap count per slot, from row word +0xE (0x1400CB000); loaded as the wrap value at 0x1400D4D9E. | [MapUITextures_Load](../functions/MapUITextures_Load.md) |
| <a id="speed"></a>`0x6E0` | speed | `float[20]` | V | 1.0 / row word +0xC per slot (0x1400CAFC8, 0x1400CAFDB); the timer's increment factor. | [MapUITextures_Load](../functions/MapUITextures_Load.md) |
| <a id="sheet_column_count"></a>`0x730` | sheet_column_count | `uint8[20]` | V | Row byte +0x10 per slot (0x1400CB023): the sheet's column count (column sheet_column_count). | [MapUITextures_Load](../functions/MapUITextures_Load.md) |
| <a id="sheet_row_count"></a>`0x744` | sheet_row_count | `uint8[20]` | V | Row byte +0x11 per slot (0x1400CB045), the sheet's row count; when both flags are non-zero only frame 0 of the slot is used (MapUITextures_Load 0x1400CB11F, MapUITextures_GetFrameTexture 0x1400D57FC). | [MapUITextures_Load](../functions/MapUITextures_Load.md) |

## Behavior

- V: the per-slot texture records (40 bytes each, two vectors of TextureObj pointers for frame 0 and 1) are separate from these arrays and read by MapUITextures_GetFrameTexture.

## Referenced by

- Observed behaviours: [MapUiTextureSheetsAreCutByTheFirstSlotsGrid](../behaviors/MapUiTextureSheetsAreCutByTheFirstSlotsGrid.md)

## Notes

Offsets are relative to the manager object; the notes cite them as +1600, +1680, +1760, +1840 and +1860.

## Open questions

? why slot 1's grid is used for every slot (MapUITextures_GetSheetGrid).
