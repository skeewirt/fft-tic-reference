# NxdDataCharaNameRow

- **Kind:** structure
- **Area:** [Unit rendering](../areas/unit-rendering.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.chara_name table (English text table; the other languages share the layout). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="name"></a>`0x8` | name | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 829 distinct values, 180 empty. |
| <a id="link"></a>`0xC` | link | `union {int32 kind; int32 id}` | V | Read in the code: The character's voice pattern as a typed reference: tag 124 gives the voice pattern id directly (the key half), tag 247 names a VoicePatternSituation (table 196) key whose first row with a met user_situation gives the id; any other tag gives no pattern. Observed in the stock rows: 74 distinct values. |
| <a id="own_name"></a>`0x14` | own_name | `uint8` | V | Read in the code: Non-zero: a unit with this name key is shown with its own stored name string (when it has one) instead of this row's name. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataCharaName](../tables/NxdDataCharaName.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
