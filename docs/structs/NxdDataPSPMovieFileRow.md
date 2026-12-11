# NxdDataPSPMovieFileRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.psp_movie_file table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="movie"></a>`0x4` | movie | `int32` | V | Read in the code: The movie id used when g_ShopModeGate is 0; the id is stored as the pending movie to play. Observed in the stock rows: 0 to 22, 8 distinct values. |
| <a id="movie_shop"></a>`0x8` | movie_shop | `int32` | V | Read in the code: The movie id used when g_ShopModeGate is nonzero; the id is stored as the pending movie to play. Observed in the stock rows: 0 to 15, 15 distinct values. |

## Referenced by

- Described by tables: [NxdDataPSPMovieFile](../tables/NxdDataPSPMovieFile.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
