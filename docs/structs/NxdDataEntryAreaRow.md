# NxdDataEntryAreaRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.entry_area table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="placement_order"></a>`0x4` | placement_order | `uint8` | V | Read in the code: The placement order of the area's placeable cells: row (area, n) gives the n-th placeable cell its rank; when any cell of the area has a non-zero rank, the search for a free cell (where the cursor jumps after a placement) takes free cells in rising rank, and from an occupied cell prefers the nearest cell of a higher rank. All 0 = no order (nearest / grid order). |

## Referenced by

- Described by tables: [NxdDataEntryArea](../tables/NxdDataEntryArea.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
