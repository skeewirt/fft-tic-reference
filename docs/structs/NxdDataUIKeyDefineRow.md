# NxdDataUIKeyDefineRow

- **Kind:** structure
- **Area:** [Input](../areas/input.md)
- **Size:** 32 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_key_define table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown08"></a>`0x8` | unknown08 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="ui_keyboard_key_icon"></a>`0xC` | ui_keyboard_key_icon | `int32` | V | Read in the code: The key of a UIKeyboardKeyIcon (table 332) row that holds the button-prompt glyph for the default keyboard layout (layout kind not 2, 3 or 4). Observed in the stock rows: 0 to 161, 103 distinct values. |
| <a id="ui_keyboard_key_icon_2"></a>`0x10` | ui_keyboard_key_icon_2 | `int32` | V | Read in the code: The key of a UIKeyboardKeyIcon (table 332) row that holds the button-prompt glyph for keyboard layout kind 2. Observed in the stock rows: 0 to 161, 102 distinct values. |
| <a id="ui_keyboard_key_icon_3"></a>`0x14` | ui_keyboard_key_icon_3 | `int32` | V | Read in the code: The key of a UIKeyboardKeyIcon (table 332) row that holds the button-prompt glyph for keyboard layout kind 3. Observed in the stock rows: 0 to 163, 103 distinct values. |
| <a id="ui_keyboard_key_icon_4"></a>`0x18` | ui_keyboard_key_icon_4 | `int32` | V | Read in the code: The key of a UIKeyboardKeyIcon (table 332) row that holds the button-prompt glyph for keyboard layout kind 4. Observed in the stock rows: 0 to 164, 103 distinct values. |
| <a id="bindable"></a>`0x1C` | bindable | `int32` | V | Read in the code: Sub_14029EF14 reads the low byte of row+0x1c (0x14029EF7F cmp byte [rdx+1Ch],0): when it is 0 the key is refused (error sound sub_140152494, except key 161). Observed in the stock rows: 0 to 257, 3 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIKeyDefine](../tables/NxdDataUIKeyDefine.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
