# NxdDataUIAddonPriorityRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_addon_priority table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ui_addon"></a>`0x4` | ui_addon | `int32` | V | Read in the code: Sub_1401D1F28 uses row+4 (0x1401D1F4E) as the key for UITable_GetRow(24, key) to find the UIAddon row whose +4 word is added to this row's +8. Observed in the stock rows: 0 to 257, 8 distinct values. |
| <a id="order_offset"></a>`0x8` | order_offset | `int32` | V | Read in the code: Sub_1401D1F28 adds row+8 to the UIAddon row's +4 word and stores the 16-bit sum at widget+0x3E, the order compared by GUICore_UpdateWidgets (0x1403D7722). Observed in the stock rows: -1 to 8, 6 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIAddonPriority](../tables/NxdDataUIAddonPriority.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
