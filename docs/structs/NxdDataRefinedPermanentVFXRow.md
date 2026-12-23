# NxdDataRefinedPermanentVFXRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_permanent_vfx table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="draw_flags"></a>`0x8` | draw_flags | `int32` | V | Read in the code: The key of the nxd.DepthBias row the effect's pictures are drawn with (corrected 2026-12-23: not flags): copied into the renderer's 22-entry table, then into the effect sprite record (byte +96 in one builder, dword +68 in another), and read by DrawList_Submit. Observed in the stock rows: 1 to 7, 4 distinct values. |

## Referenced by

- Described by tables: [NxdDataRefinedPermanentVFX](../tables/NxdDataRefinedPermanentVFX.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
