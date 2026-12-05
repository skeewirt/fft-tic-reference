# NxdDataUIMenuSortListRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_menu_sort_list table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ui_text"></a>`0x4` | ui_text | `int32` | V | Read in the code: UI text line of the sort menu entry (the 'Title' text of line n). Observed in the stock rows: 452 to 3247, 23 distinct values. |
| <a id="unknown08"></a>`0x8` | unknown08 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 88, 3 distinct values. |
| <a id="sort_type"></a>`0xC` | sort_type | `int32` | V | Read in the code: The sort rule the list applies when this entry is chosen (-1 when the row is missing = the list's default order). Observed in the stock rows: 0 to 13, 10 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIMenuSortList](../tables/NxdDataUIMenuSortList.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
