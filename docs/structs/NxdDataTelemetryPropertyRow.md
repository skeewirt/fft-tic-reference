# NxdDataTelemetryPropertyRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.telemetry_property table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="name"></a>`0x4` | name | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 28 distinct values, 1 empty. |
| <a id="value_kind"></a>`0x8` | value_kind | `int32` | V | Read in the code: Kind of value the telemetry property holds, in the engine's property numbering: 1 string, 2 int32, 3 uint32, 4 int64, 5 uint64, 6 float, 7 double, 8 bool; the stock rows also use 12 (lists such as secondaryActors, availableActivities), 17 (mapPosition) and 21, which build no plain value. Observed in the stock rows: 0 to 21, 7 distinct values. |

## Referenced by

- Described by tables: [NxdDataTelemetryProperty](../tables/NxdDataTelemetryProperty.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
