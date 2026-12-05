# NxdDataScenarioIdRow

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.scenario_id table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="event_ids"></a>`0x4` | event_ids | `int32[] {int32 offset; uint32 count}` | M | Measured over every stock row: Every value is a key of nxd.EventId. Observed in the stock rows: 350 distinct values. |
| <a id="scion_files"></a>`0xC` | scion_files | `int32` | V | Read in the code: ScionFiles key: the dialogue text file loaded for the events of this scenario step. Observed in the stock rows: 0 to 2164, 349 distinct values. |

## Referenced by

- Described by tables: [NxdDataScenarioId](../tables/NxdDataScenarioId.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
