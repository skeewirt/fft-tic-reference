# NxdDataSeadEventRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.sead_event table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="on_event"></a>`0x8` | on_event | `string (int32 offset)` | V | Read in the code: SEAD event name for the 'on' state; it is opened into a new player object when the key is switched on, and that player is then started. Observed in the stock rows: 14 distinct values, 2 empty. |
| <a id="off_event"></a>`0xC` | off_event | `string (int32 offset)` | V | Read in the code: Second SEAD event name; when the key is switched off and the player is not in state 2, this event is loaded and run before the player is freed. Observed in the stock rows: 3 distinct values, 10 empty. |

## Referenced by

- Described by tables: [NxdDataSeadEvent](../tables/NxdDataSeadEvent.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
