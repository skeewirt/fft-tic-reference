# NxdDataUIEquipDetailNumParamRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_equip_detail_num_param table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ui_unit_status_num_param"></a>`0x4` | ui_unit_status_num_param | `int32` | V | Read in the code: Key of the UIUnitStatusNumParam row (icon, value text, percent flag) used for this equipment parameter. Observed in the stock rows: 0 to 19, 9 distinct values. |
| <a id="ui_text"></a>`0x8` | ui_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 1739, 9 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIEquipDetailNumParam](../tables/NxdDataUIEquipDetailNumParam.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
