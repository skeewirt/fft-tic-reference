# NxdDataUIUnitStatusNumParamRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_unit_status_num_param table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="icon_part"></a>`0x4` | icon_part | `int32` | V | Read in the code: Part (frame) index of the parameter's 'Icon' image. Observed in the stock rows: 1 to 21, 19 distinct values. |
| <a id="ui_text"></a>`0x8` | ui_text | `int32` | V | Read in the code: UI text line that formats the parameter's value (a number template, with '%' for percent stats). Observed in the stock rows: 187 to 639, 17 distinct values. |
| <a id="percent"></a>`0xC` | percent | `uint8` | V | Read in the code: (byte) 1 = the parameter is a percentage: the board plays 'ShowPercent' (else 'HidePercent'). |

## Referenced by

- Described by tables: [NxdDataUIUnitStatusNumParam](../tables/NxdDataUIUnitStatusNumParam.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
