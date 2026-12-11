# NxdDataUIFilePathExchangeRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_file_path_exchange table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="paths"></a>`0x4` | paths | `string (int32 offset)[] {int32 offset; uint32 count}` | V | Read in the code: List of alternative resource paths (one per platform); the code compares the caller's path with element a7 and, on a match, copies element a6 into the output. Observed in the stock rows: 5 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIFilePathExchange](../tables/NxdDataUIFilePathExchange.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
