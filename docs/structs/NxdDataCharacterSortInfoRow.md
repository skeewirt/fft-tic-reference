# NxdDataCharacterSortInfoRow

- **Kind:** structure
- **Area:** [Unit rendering](../areas/unit-rendering.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.character_sort_info table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `int16` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: -1 to 22, 14 distinct values. |
| <a id="sort_sign"></a>`0x6` | sort_sign | `uint8` | V | Read in the code: 0 reverses the unit-list comparison for this sort key (returns -difference, i.e. descending); any nonzero value keeps the direct comparison (ascending). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="unknown07"></a>`0x7` | unknown07 | `uint8` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |

## Referenced by

- Described by tables: [NxdDataCharacterSortInfo](../tables/NxdDataCharacterSortInfo.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
