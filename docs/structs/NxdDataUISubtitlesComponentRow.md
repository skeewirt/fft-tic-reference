# NxdDataUISubtitlesComponentRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_subtitles_component table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="component_name"></a>`0x8` | component_name | `string (int32 offset)` | V | Read in the code: Name of the widget component (descendant node) that the subtitle uses; the code finds that descendant under the widget and keeps it in an 80-slot array. Observed in the stock rows: 13 distinct values, 0 empty. |
| <a id="part_name"></a>`0xC` | part_name | `string (int32 offset)` | V | Read in the code: Name of a part inside that component; the code looks it up as a named part of the component's +272 gadget and keeps it only when the part kind is 3. Observed in the stock rows: 21 distinct values, 35 empty. |

## Referenced by

- Described by tables: [NxdDataUISubtitlesComponent](../tables/NxdDataUISubtitlesComponent.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
