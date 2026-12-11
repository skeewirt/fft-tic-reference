# NxdDataUIKeyboardTypeRow

- **Kind:** structure
- **Area:** [Input](../areas/input.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_keyboard_type table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="key_code"></a>`0x8` | key_code | `int32` | V | Read in the code: Sub_1400F200C (0x1400F2070 mov edi,[rsi+rax*4+8], five-slot loop) remaps every 16-bit binding of layout 1 to the same slot of this keyboard type. Observed in the stock rows: 65 to 81, 2 distinct values. |
| <a id="key_code_2"></a>`0xC` | key_code_2 | `int32` | V | Read in the code: Sub_1400F200C (0x1400F2070 mov edi,[rsi+rax*4+8], five-slot loop) remaps every 16-bit binding of layout 1 to the same slot of this keyboard type. Observed in the stock rows: 65 to 81, 2 distinct values. |
| <a id="key_code_3"></a>`0x10` | key_code_3 | `int32` | V | Read in the code: Sub_1400F200C (0x1400F2070 mov edi,[rsi+rax*4+8], five-slot loop) remaps every 16-bit binding of layout 1 to the same slot of this keyboard type. Observed in the stock rows: 87 to 90, 2 distinct values. |
| <a id="key_code_4"></a>`0x14` | key_code_4 | `int32` | V | Read in the code: Sub_1400F200C (0x1400F2070 mov edi,[rsi+rax*4+8], five-slot loop) remaps every 16-bit binding of layout 1 to the same slot of this keyboard type. Observed in the stock rows: 89 to 90, 2 distinct values. |
| <a id="key_code_5"></a>`0x18` | key_code_5 | `int32` | V | Read in the code: Sub_1400F200C (0x1400F2070 mov edi,[rsi+rax*4+8], five-slot loop) remaps every 16-bit binding of layout 1 to the same slot of this keyboard type. Observed in the stock rows: 87 to 90, 3 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIKeyboardType](../tables/NxdDataUIKeyboardType.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
