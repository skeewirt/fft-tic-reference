# NxdDataUIKeyboardKeyIconRow

- **Kind:** structure
- **Area:** [Input](../areas/input.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_keyboard_key_icon table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="icon_id"></a>`0x4` | icon_id | `int32` | V | Read in the code: Sub_1400F6C58 returns row+4 (0x1400F6C7A mov ebx,[rax+4]) as the icon id for a key. Observed in the stock rows: 0 to 1265, 167 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIKeyboardKeyIcon](../tables/NxdDataUIKeyboardKeyIcon.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
