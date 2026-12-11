# NxdDataPostEffectLUTRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.post_effect_lut table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="color_r"></a>`0x8` | color_r | `float32` | V | Read in the code: First of three target colour components of the screen colour lookup; it is lerped from the current colour into a three-float RGB block that the post pass uses. Observed in the stock rows: 0.4 to 2, 22 distinct values. |
| <a id="color_g"></a>`0xC` | color_g | `float32` | V | Read in the code: Second target colour component of the same three-float block. Observed in the stock rows: 0.439 to 2, 22 distinct values. |
| <a id="color_b"></a>`0x10` | color_b | `float32` | V | Read in the code: Third target colour component of the same three-float block. Observed in the stock rows: 0.386 to 2, 22 distinct values. |

## Referenced by

- Described by tables: [NxdDataPostEffectLUT](../tables/NxdDataPostEffectLUT.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
