# NxdDataGuideCategoryRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.guide_category table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="tab_text"></a>`0x8` | tab_text | `int32` | V | Read in the code: Sub_14017BB30 builds the category tab buttons: it fetches this row by index and sets the tab's text id (node+248) to row+8 (0x14017BC34). Observed in the stock rows: 0 to 3244, 10 distinct values. |
| <a id="title_text"></a>`0xC` | title_text | `int32` | V | Read in the code: Sub_14017D144 sets the guide page title text node (a1+528) from row+0x0c (0x14017D393) and skips it when 0. Observed in the stock rows: 0 to 3964, 10 distinct values. |

## Referenced by

- Described by tables: [NxdDataGuideCategory](../tables/NxdDataGuideCategory.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
