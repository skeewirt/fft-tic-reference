# NxdDataUIKeyConfigRow

- **Kind:** structure
- **Area:** [Input](../areas/input.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_key_config table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="ui_key_assigns"></a>`0x8` | ui_key_assigns | `int32[] {int32 offset; uint32 count}` | V | Read in the code: The input actions (UIKeyAssign rows) that move together when the player rebinds key-config entry i: every keyboard binding of these actions that uses the first action's default key is set to the player's key for entry i. Observed in the stock rows: 12 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIKeyConfig](../tables/NxdDataUIKeyConfig.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
