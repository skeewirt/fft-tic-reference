# NxdDataTransitionRow

- **Kind:** structure
- **Area:** [Display](../areas/display.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.transition table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="fade_type"></a>`0x4` | fade_type | `int32` | V | Read in the code: Kind of screen fade: 1 = black on fade layer 1, 2 = white on layer 1, 3 = black on layer 0, 4 = white on layer 0. Observed in the stock rows: 1 in every row. |
| <a id="begin_fade_time"></a>`0x8` | begin_fade_time | `float32` | V | Read in the code: Seconds the fade takes when the transition begins (the screen is covered). Observed in the stock rows: 0 to 1, 5 distinct values. |
| <a id="hold_time"></a>`0xC` | hold_time | `float32` | V | Read in the code: Extra seconds the begin phase waits after its fade before the transition counts as done. Observed in the stock rows: 0 to 1.5, 4 distinct values. |
| <a id="end_fade_time"></a>`0x10` | end_fade_time | `float32` | V | Read in the code: Seconds the fade takes when the transition ends (the screen is uncovered). Observed in the stock rows: 0 to 1, 3 distinct values. |

## Referenced by

- Described by tables: [NxdDataTransition](../tables/NxdDataTransition.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
