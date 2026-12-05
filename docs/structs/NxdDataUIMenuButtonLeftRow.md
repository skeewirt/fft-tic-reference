# NxdDataUIMenuButtonLeftRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 32 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_menu_button_left table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="button_texts"></a>`0x8` | button_texts | `int32[] {int32 offset; uint32 count}` | V | Read in the code: UI text line of each button's title (button i gets entry i); a 0 entry or a missing one leaves the title as it is. Observed in the stock rows: 7 distinct values. |
| <a id="help_texts"></a>`0x10` | help_texts | `int32[] {int32 offset; uint32 count}` | V | Read in the code: UI text line shown in the screen's text area while button i is under the cursor. Observed in the stock rows: 8 distinct values. |
| <a id="icon_parts"></a>`0x18` | icon_parts | `uint8[] {int32 offset; uint32 count}` | V | Read in the code: Part (frame) index of each button's 'Icon' image; the list's length (at most 3) is also the number of buttons the column shows ('Button02' / 'Button03' layout). Observed in the stock rows: 6 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIMenuButtonLeft](../tables/NxdDataUIMenuButtonLeft.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
