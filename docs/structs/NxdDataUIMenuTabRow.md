# NxdDataUIMenuTabRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_menu_tab table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ui_text"></a>`0x4` | ui_text | `int32` | V | Read in the code: UI text line of a main-menu tab header ('TabButtonHeader%02u' / 'TabText' / 'Title'); the set's row count picks the 'TabAll' (1 row) or 'TabSystem' (4 rows) layout. Observed in the stock rows: 410 to 414, 4 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIMenuTab](../tables/NxdDataUIMenuTab.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
