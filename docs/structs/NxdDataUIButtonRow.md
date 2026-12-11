# NxdDataUIButtonRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_button table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="texture_part"></a>`0x4` | texture_part | `string (int32 offset)` | V | Read in the code: Name of the button's texture part; the code formats it into 'ui/platform/<platform>/textureparts/<name>_uitx' and asks the widget for that slot group. Observed in the stock rows: 20 distinct values, 1 empty. |
| <a id="unknown08"></a>`0x8` | unknown08 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 2 distinct values, 20 empty. |

## Referenced by

- Described by tables: [NxdDataUIButton](../tables/NxdDataUIButton.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
