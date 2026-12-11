# NxdDataConfigItemCursorMoveTypeRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.config_item_cursor_move_type table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="value"></a>`0x4` | value | `int32` | V | Read in the code: The option's stored value: ConfigMenu_ReadSettings compares it with the live setting (cmp [row+4] at 0x14018D645) to find which option is selected. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="unknown08"></a>`0x8` | unknown08 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 3541 to 3542, 2 distinct values. |
| <a id="help_text"></a>`0xC` | help_text | `int32` | V | Read in the code: ConfigMenu_SetHelpText item 16: when g_InputModule+13696 != 1 it reads row+0x0c as the help text id (the mov eax,[rax+0Ch] load in the item-16 block of 0x1401928AC). Observed in the stock rows: 3539 to 3540, 2 distinct values. |
| <a id="help_text_2"></a>`0x10` | help_text_2 | `int32` | V | Read in the code: ConfigMenu_SetHelpText item 16: when g_InputModule+13696 == 1 it reads row+0x10 instead of +0x0c as the help text id (the second load in 0x1401928AC). Observed in the stock rows: 3585 to 3586, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataConfigItemCursorMoveType](../tables/NxdDataConfigItemCursorMoveType.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
