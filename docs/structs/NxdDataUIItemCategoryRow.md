# NxdDataUIItemCategoryRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 32 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_item_category table (English text table; the other languages share the layout). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="name"></a>`0x4` | name | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 35 distinct values, 0 empty. |
| <a id="unknown08"></a>`0x8` | unknown08 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="unknown0c"></a>`0xC` | unknown0c | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 1.67772e+07 in every row. |
| <a id="unknown10"></a>`0x10` | unknown10 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="town_icon_node"></a>`0x14` | town_icon_node | `int32` | V | Read in the code: Number of the town information panel's node IconEquipCategoryNN that shows this category's symbol (WorldMapLocationPanel_Init at 0x14016013A formats IconEquipCategory%02d with it and binds that node to the category); -1 = the panel has no node for it. Observed in the stock rows: -1 to 33, 32 distinct values. |
| <a id="unknown18"></a>`0x18` | unknown18 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 3, 4 distinct values. |
| <a id="unknown1c"></a>`0x1C` | unknown1c | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |

## Referenced by

- Described by tables: [NxdDataUIItemCategory](../tables/NxdDataUIItemCategory.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
