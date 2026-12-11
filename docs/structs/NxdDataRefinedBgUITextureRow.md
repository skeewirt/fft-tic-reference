# NxdDataRefinedBgUITextureRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_bg_ui_texture table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="refined_bg_ui_texture_frameses"></a>`0x4` | refined_bg_ui_texture_frameses | `int32[] {int32 offset; uint32 count}` | M | Measured over every stock row: Every value is a key of nxd.RefinedBgUITextureFrames. Observed in the stock rows: 19 distinct values. |
| <a id="frames_per_step"></a>`0xC` | frames_per_step | `int16` | V | Read in the code: The frame timer of each UI-texture slot advances by delta/frames_per_step per rendered frame, so a value of 3 changes the texture every third frame. Observed in the stock rows: 1 to 3, 2 distinct values. |
| <a id="frame_count"></a>`0xE` | frame_count | `int16` | V | Read in the code: The number of animation frames of the slot's texture; the frame timer wraps modulo this value. Observed in the stock rows: 0 to 29, 2 distinct values. |
| <a id="sheet_column_count"></a>`0x10` | sheet_column_count | `uint8` | V | Read in the code: The column count of the slot's texture sheet. With the +0x11 row count also non-zero the slot is a static sheet: MapUITextures_Load clamps the frame count to 1 and MapUITextures_GetFrameTexture always returns frame 0. The pair is also used as a UV divisor: HdLayer_BuildTextures calls sub_1400CB45C, which reads the copies at manager+1841/+1861, computes 1/columns and 1/rows, and the caller multiplies the frame index's U part by 1/columns to get the sheet sub-rectangle. Observed in the stock rows: 0 to 6, 2 distinct values. |
| <a id="sheet_row_count"></a>`0x11` | sheet_row_count | `uint8` | V | Read in the code: The row count of the slot's texture sheet. With the +0x10 column count also non-zero the slot is a static sheet (frame 0, count 1); the pair is the grid used to turn a sheet frame index into UVs, and this byte divides the V coordinate (1/rows). Observed in the stock rows: 0 to 5, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataRefinedBgUITexture](../tables/NxdDataRefinedBgUITexture.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
