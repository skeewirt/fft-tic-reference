# NxdDataUISubMenuRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_sub_menu table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="tab_texts"></a>`0x8` | tab_texts | `int32[] {int32 offset; uint32 count}` | V | Read in the code: TabBar_SetTable reads the tab title text ids from row + dword(+8) (0x1402A97AC: 4*v5 + *((int*)row+2)) for v5 = 0..min(count,4)-1 and puts each into a tab node's +248. Observed in the stock rows: 3 distinct values. |
| <a id="keeps_focus_on_select"></a>`0x10` | keeps_focus_on_select | `int32` | V | Read in the code: Decides whether changing the selected tab also drops the keyboard focus: a zero makes TabBar_Select clear the focus (and the tab bar never takes it), a non-zero keeps the focus and only moves the cursor-over highlight. Observed in the stock rows: 1 in every row. |

## Referenced by

- Described by tables: [NxdDataUISubMenu](../tables/NxdDataUISubMenu.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
