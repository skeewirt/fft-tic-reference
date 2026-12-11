# NxdDataUIOpCreditRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 32 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_op_credit table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="kind"></a>`0x4` | kind | `int32` | V | Read in the code: Entry kind that selects which credit element the row builds: 0x1E..0x26 choose the eight handlers, anything else only adds the fixed line advance. Observed in the stock rows: 0 to 38, 9 distinct values. |
| <a id="text"></a>`0x8` | text | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 55 distinct values, 38 empty. |
| <a id="x_percent"></a>`0xC` | x_percent | `float32` | V | Read in the code: Horizontal position of the credit element as a percentage of 1920 pixels, added to the element's current x. Observed in the stock rows: 0 to 10, 3 distinct values. |
| <a id="y_percent"></a>`0x10` | y_percent | `float32` | V | Read in the code: Vertical position of the credit element as a percentage of 1080 pixels, added to the current line's y cursor. Observed in the stock rows: 0 to 60, 3 distinct values. |
| <a id="unknown14"></a>`0x14` | unknown14 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="left_side"></a>`0x18` | left_side | `int32` | V | Read in the code: 1 makes the handler use the left-hand text/name part ('TextLine1' / 'NameL'); 0 keeps the previous row's value, so a run of rows inherits the side. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="unknown1c"></a>`0x1C` | unknown1c | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIOpCredit](../tables/NxdDataUIOpCredit.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
