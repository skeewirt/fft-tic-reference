# NxdDataConfigCategoryRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.config_category table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="config_items"></a>`0x4` | config_items | `int32[] {int32 offset; uint32 count}` | M | Measured over every stock row: Every value is a key of nxd.ConfigItem. Observed in the stock rows: 11 distinct values. |
| <a id="name_text"></a>`0xC` | name_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 3612, 10 distinct values. |

## Referenced by

- Described by tables: [NxdDataConfigCategory](../tables/NxdDataConfigCategory.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
