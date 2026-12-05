# NxdDataUIElementAttributeRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_element_attribute table (English text table; the other languages share the layout). The key is not stored in the row: it is in the file's entry index. Verdict: text.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="name"></a>`0x4` | name | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 8 distinct values, 0 empty. |
| <a id="icon_part"></a>`0x8` | icon_part | `uint8` | V | Read in the code: (byte) part (frame) index of the element icon shown for a weapon / ability of this element; 0 = no icon ('HideElement'). Observed in the stock rows: 1 to 8, 8 distinct values. |
| <a id="sort_order"></a>`0x9` | sort_order | `uint8` | V | Read in the code: (byte) display order of the elements in the equipment detail lines (ascending). Observed in the stock rows: 1 to 8, 8 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIElementAttribute](../tables/NxdDataUIElementAttribute.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
