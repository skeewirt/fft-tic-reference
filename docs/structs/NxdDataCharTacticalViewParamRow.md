# NxdDataCharTacticalViewParamRow

- **Kind:** structure
- **Area:** [Unit rendering](../areas/unit-rendering.md)
- **Size:** 32 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.char_tactical_view_param table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="unknown08"></a>`0x8` | unknown08 | `float32[] {int32 offset; uint32 count}` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 3 distinct values. |
| <a id="unknown10"></a>`0x10` | unknown10 | `float32[] {int32 offset; uint32 count}` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 1 distinct values. |
| <a id="unknown18"></a>`0x18` | unknown18 | `float32[] {int32 offset; uint32 count}` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataCharTacticalViewParam](../tables/NxdDataCharTacticalViewParam.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
