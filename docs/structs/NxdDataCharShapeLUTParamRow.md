# NxdDataCharShapeLUTParamRow

- **Kind:** structure
- **Area:** [Unit rendering](../areas/unit-rendering.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.char_shape_lut_param table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="lut_width"></a>`0x8` | lut_width | `float32` | V | Read in the code: The width of the character LUT region (W in the LUT UV formula): the float is copied into the LUT record and later the chara LUT lookup divides the quad's x extent by W*64. Observed in the stock rows: 0.225 to 0.9, 7 distinct values. |
| <a id="lut_height"></a>`0xC` | lut_height | `float32` | V | Read in the code: The height of the character LUT region (H in the LUT UV formula): the float is copied into the LUT record and later the chara LUT lookup divides the quad's y extent by H*64. Observed in the stock rows: 0.175 to 2.5, 11 distinct values. |
| <a id="lut_offset_x"></a>`0x10` | lut_offset_x | `int16` | V | Read in the code: The x offset of the character LUT region (P in the LUT UV formula): the short is copied into the LUT record and added to the quad's horizontal extent before dividing by the width. Observed in the stock rows: 0 in every row. |
| <a id="lut_offset_y"></a>`0x12` | lut_offset_y | `int16` | V | Read in the code: The y offset of the character LUT region (Q in the LUT UV formula): the short is copied into the LUT record and added to the quad's vertical extent before dividing by the height. Observed in the stock rows: -40 to 16, 10 distinct values. |

## Referenced by

- Described by tables: [NxdDataCharShapeLUTParam](../tables/NxdDataCharShapeLUTParam.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
