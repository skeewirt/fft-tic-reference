# NxdDataCollectionRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 44 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.collection table (English text table; the other languages share the layout). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="category"></a>`0x8` | category | `int32` | V | Read in the code: Picks which of the two Collection lists (tabs) the entry is listed in: 0 = treasures (detail state 'Treasure'), 1 = unexplored lands (detail state 'Unexplored'). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="event_var"></a>`0xC` | event_var | `int32` | V | Read in the code: The scene variable that marks the entry as obtained; the entry is listed (and counted) only when SceneVar_Read(value) is non-zero. Observed in the stock rows: 801 to 863, 43 distinct values. |
| <a id="icon"></a>`0x10` | icon | `int32` | V | Read in the code: Icon id of the picture shown in the Collection detail panel. Observed in the stock rows: 200 to 265, 43 distinct values. |
| <a id="name"></a>`0x14` | name | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 43 distinct values, 0 empty. |
| <a id="description"></a>`0x18` | description | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 43 distinct values, 0 empty. |
| <a id="description_formatted"></a>`0x1C` | description_formatted | `string (int32 offset)` | V | Read in the code: The description text shown in the 'obtained' panel; when it is empty the panel uses the plain description (+0x18). Observed in the stock rows: 43 distinct values, 0 empty. |
| <a id="sort_order"></a>`0x20` | sort_order | `int32` | V | Read in the code: Order of the entry inside its Collection list (ascending). Observed in the stock rows: 1 to 43, 43 distinct values. |
| <a id="list_image"></a>`0x24` | list_image | `int32` | V | Read in the code: Frame of the 'ImageCollection' picture part shown on the entry's row in the Collection list. Observed in the stock rows: 1 to 43, 43 distinct values. |
| <a id="icon_2"></a>`0x28` | icon_2 | `int32` | V | Read in the code: Icon id shown in the 'obtained' panel when the entry is obtained. Observed in the stock rows: 521 to 576, 43 distinct values. |

## Referenced by

- Described by tables: [NxdDataCollection](../tables/NxdDataCollection.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
