# NxdDataTelemetryEventRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.telemetry_event table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="telemetry_event_definition"></a>`0x8` | telemetry_event_definition | `int32` | V | Read in the code: Key of the TelemetryEventDefinition row (table 131) that names this event; every route from an event row to its name goes through NxdTable_GetRowById(131, row[+0x08]). Observed in the stock rows: 0 to 7, 8 distinct values. |
| <a id="property_refs"></a>`0xC` | property_refs | `struct[] {int32 offset; uint32 count}` | V | Read in the code: Array of 8-byte property references; element +0 is a u16 kind and element +4 a row key: kind 201 names a TelemetryPropertyValue row (table 132) whose string array is appended to the event's values, kind 338 names a TelemetryObject row (table 314) whose name string is appended. Observed in the stock rows: 6 distinct values. |

## Referenced by

- Described by tables: [NxdDataTelemetryEvent](../tables/NxdDataTelemetryEvent.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
