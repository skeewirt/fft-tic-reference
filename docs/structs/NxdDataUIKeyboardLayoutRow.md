# NxdDataUIKeyboardLayoutRow

- **Kind:** structure
- **Area:** [Input](../areas/input.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_keyboard_layout table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="layout_name"></a>`0x8` | layout_name | `string (int32 offset)` | V | Read in the code: Sub_1400F1EFC formats the current keyboard layout code as '#%08X' and compares it with the string at row + dword(+8) (0x1400F1F8B. Observed in the stock rows: 26 distinct values, 1 empty. |
| <a id="layout_id"></a>`0xC` | layout_id | `int32` | V | Read in the code: Sub_1400F1EFC stores row+0x0c (0x1400F1F84 mov esi,[rax+0Ch]) into g_InputModule byte +13726 (0x1400F1FB8 reloads it) and calls sub_1400F2550, i.e. Observed in the stock rows: 1 to 6, 6 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIKeyboardLayout](../tables/NxdDataUIKeyboardLayout.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
