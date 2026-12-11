# NxdDataUISituationSubtitlesShowtimeRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_situation_subtitles_showtime table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="showtime"></a>`0x4` | showtime | `float32` | V | Read in the code: Number of seconds the event caption stays up; it is copied into the caption node's duration field and the caption hides itself when the accumulated time passes it. Observed in the stock rows: 2 to 10, 6 distinct values. |

## Referenced by

- Described by tables: [NxdDataUISituationSubtitlesShowtime](../tables/NxdDataUISituationSubtitlesShowtime.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
