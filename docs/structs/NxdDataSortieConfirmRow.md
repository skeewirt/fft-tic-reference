# NxdDataSortieConfirmRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 48 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.sortie_confirm table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="map"></a>`0x4` | map | `int32` | M | Measured over every stock row: Every value is a key of nxd.Map. Observed in the stock rows: 0 to 91, 28 distinct values. |
| <a id="base_picture"></a>`0x8` | base_picture | `int32` | V | Read in the code: Number of the 'base_%02d' picture shown in the window's first image; 0 or above 26 leaves it unchanged. Observed in the stock rows: 0 to 14, 5 distinct values. |
| <a id="second_picture"></a>`0xC` | second_picture | `int32` | V | Read in the code: Only -1 is acted on: the window's second image ('Image01') then gets UI texture path row 2 and is made visible; any other value leaves that image as the layout has it. Observed in the stock rows: -1 in every row. |
| <a id="event_text"></a>`0x10` | event_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 1507, 3 distinct values. |
| <a id="left_face"></a>`0x14` | left_face | `int32` | V | Read in the code: Face number of the left portrait, used only when no party unit has look 1, 2 or 3. Observed in the stock rows: -1 to 3, 2 distinct values. |
| <a id="max_units_text"></a>`0x18` | max_units_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 1502, 3 distinct values. |
| <a id="right_face"></a>`0x1C` | right_face | `int32` | V | Read in the code: Face number of the right portrait. Observed in the stock rows: -1 to 172, 31 distinct values. |
| <a id="threat_text"></a>`0x20` | threat_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 1505, 4 distinct values. |
| <a id="button_texts"></a>`0x24` | button_texts | `int32` | V | Read in the code: UI text lines of the confirm window's buttons, all but the last (button count = the list's length + 1, at least 2); the window reads the list from the row with key 0 only (sub_140144E24 is always called with key 0), so the other rows' lists are not shown. Observed in the stock rows: 48 in every row. |
| <a id="shows_window"></a>`0x2C` | shows_window | `uint8` | V | Read in the code: 0 = no confirm window for this sortie; non-zero = the window opens. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataSortieConfirm](../tables/NxdDataSortieConfirm.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
