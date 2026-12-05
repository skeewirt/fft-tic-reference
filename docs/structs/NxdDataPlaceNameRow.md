# NxdDataPlaceNameRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.place_name table (English text table; the other languages share the layout). The key is not stored in the row: it is in the file's entry index. Verdict: text.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="place_name"></a>`0x8` | place_name | `int32` | V | Read in the code: Key of a second PlaceName row whose title is shown as the second text line of the place caption (state 'Line2'); 0 shows the title alone (one-line form). Observed in the stock rows: 0 in every row. |
| <a id="title"></a>`0xC` | title | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 154 distinct values, 62 empty. |
| <a id="map_label"></a>`0x10` | map_label | `string (int32 offset)` | V | Read in the code: The label the world map shows on a location node when it is not empty (a form with line breaks); empty uses the title (+0xC). Observed in the stock rows: 3 distinct values, 255 empty. |

## Referenced by

- Described by tables: [NxdDataPlaceName](../tables/NxdDataPlaceName.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
