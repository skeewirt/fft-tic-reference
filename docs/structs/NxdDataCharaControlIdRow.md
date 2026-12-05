# NxdDataCharaControlIdRow

- **Kind:** structure
- **Area:** [Unit rendering](../areas/unit-rendering.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.chara_control_id table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="event_unit_id"></a>`0x8` | event_unit_id | `uint8` | V | Read in the code: The battle unit id (the byte a unit carries at battle unit +401) that a CharaControlId key stands for: event-time lookups find the unit with this id, a spawn entry gets it as the placed unit's id, and battle conditions get it as their unit argument. Observed in the stock rows: 0 to 139, 77 distinct values. |

## Referenced by

- Described by tables: [NxdDataCharaControlId](../tables/NxdDataCharaControlId.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
