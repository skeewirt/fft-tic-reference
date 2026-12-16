# NxdDataRefinedBgAnimRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_bg_anim table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="kind"></a>`0x4` | kind | `int32` | V | Read in the code: Animation-entry kind; a row with kind 0 aborts the whole map-animation load, and the map's animation lookup only accepts kinds 1, 2, 5, 6 and 7. Observed in the stock rows: 0 to 6, 7 distinct values. |
| <a id="anim_id"></a>`0x8` | anim_id | `int32` | V | Read in the code: Byte stored as the second word of the animation entry; the map-animation lookup matches that word against the animation id it is asked for. Observed in the stock rows: 0 to 17, 18 distinct values. |

## Referenced by

- Described by tables: [NxdDataRefinedBgAnim](../tables/NxdDataRefinedBgAnim.md)
- Observed behaviours: [HdDoorsOpenByEventNumber](../behaviors/HdDoorsOpenByEventNumber.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
