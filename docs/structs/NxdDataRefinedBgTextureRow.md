# NxdDataRefinedBgTextureRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 40 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_bg_texture table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="variation_textures"></a>`0x8` | variation_textures | `string (int32 offset)[] {int32 offset; uint32 count}` | V | Read in the code: The texture names of this slot and type, one per map variation: when no kind code is set, the name at the map's variation index is used; a name ending in 0 is a frame series (frame k > 0 replaces the 0 by k); the file is bg/textures/<map id, 3 digits>/<name>.tga. |
| <a id="variation_frame_counts"></a>`0x10` | variation_frame_counts | `int32[] {int32 offset; uint32 count}` | V | Read in the code: The frame count of the name at the same index of variation_textures: frame k is requested only while k is below it (1 = a single texture, 0 or a missing count = never requested); the same count minus one is stored per slot and type by MapTextures_SlotVariantCode. |
| <a id="kind_textures"></a>`0x18` | kind_textures | `string (int32 offset)[] {int32 offset; uint32 count}` | V | Read in the code: The texture names of this slot and type, one per kind code (index = kind - 1, the lighting variant chosen for random battles); used instead of variation_textures when the map's kind code is set; same naming as variation_textures. |
| <a id="kind_frame_counts"></a>`0x20` | kind_frame_counts | `int32[] {int32 offset; uint32 count}` | V | Read in the code: The frame count of the name at the same index of kind_textures (the second pair of variation_frame_counts): a frame is requested only while its number is below it; minus one it is stored per slot like variation_frame_counts. |

## Referenced by

- Described by tables: [NxdDataRefinedBgTexture](../tables/NxdDataRefinedBgTexture.md)
- Observed behaviours: [MapLightingPicturesLieOverTheirSlotOnce](../behaviors/MapLightingPicturesLieOverTheirSlotOnce.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names. The two (names, frame counts) pairs are read by MapTextures_NameOfFrame; a name with no count at its index is never requested.

## Open questions

None recorded.
