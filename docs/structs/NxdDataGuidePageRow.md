# NxdDataGuidePageRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.guide_page table (English text table; the other languages share the layout). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="icons"></a>`0x8` | icons | `int32[] {int32 offset; uint32 count}` | M | Measured over every stock row: Every value is a key of nxd.Icon. Observed in the stock rows: 93 distinct values. |
| <a id="text"></a>`0x10` | text | `string (int32 offset)` | V | Read in the code: The body text of the guide page, shown in the guide window's scrolling text block. Observed in the stock rows: 408 distinct values, 2 empty. |
| <a id="title"></a>`0x14` | title | `string (int32 offset)` | V | Read in the code: The page heading shown above the guide page; page 0's heading is also the guide's name in the guide list. Observed in the stock rows: 232 distinct values, 2 empty. |

## Referenced by

- Described by tables: [NxdDataGuidePage](../tables/NxdDataGuidePage.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
