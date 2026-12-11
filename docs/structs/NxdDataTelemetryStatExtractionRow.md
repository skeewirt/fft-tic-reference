# NxdDataTelemetryStatExtractionRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.telemetry_stat_extraction table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="telemetry_event_definition"></a>`0x4` | telemetry_event_definition | `int32` | V | Read in the code: Key of the TelemetryEventDefinition row the extraction is filed under: TelemetryDb_BuildStats looks it up with TelemetryDb_FindEventDefinition (the event-definition table at database +104) and files the extraction there. Stock rows: 7 (updateTrophy). Observed in the stock rows: 0 to 7, 2 distinct values. |
| <a id="telemetry_property"></a>`0x8` | telemetry_property | `int32` | V | Read in the code: Key of a TelemetryProperty row, looked up with TelemetryDb_FindProperty; match_value is parsed with that property's value_kind. Stock rows: 27 (trophyObjectId). That an event must carry this property with match_value rests on the stock rows (I): the code that applies an extraction to an event was not read. Observed in the stock rows: 0 to 27, 2 distinct values. |
| <a id="comparison"></a>`0xC` | comparison | `int32` | V | Read in the code: How the event's telemetry_property value is compared with match_value before the extraction applies (sub_1400A2CD8): 1 equal, 2 not equal, 3 less, 4 less or equal, 5 greater, 6 greater or equal. Stock: 1. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="match_value"></a>`0x10` | match_value | `string (int32 offset)` | M | Measured over every stock row: The value (as text) telemetry_property must have, '1001' to '1049'; code: parsed with that property's value_kind by TelemetryDb_BuildStats. Observed in the stock rows: 50 distinct values, 1 empty. |
| <a id="telemetry_property_2"></a>`0x14` | telemetry_property_2 | `int32` | V | Read in the code: Key of a second TelemetryProperty row, looked up with TelemetryDb_FindProperty. Stock rows: 26 (trophyProgressValue); that its value is the one sent to the stat rests on the stock rows (I). Observed in the stock rows: 0 to 26, 2 distinct values. |
| <a id="telemetry_stat"></a>`0x18` | telemetry_stat | `int32` | M | Measured over every stock row: Key of the TelemetryStat row the value goes to (row n names stat n); code: kept in the extraction record by TelemetryDb_BuildStats. Observed in the stock rows: 0 to 1049, 50 distinct values. |

## Referenced by

- Described by tables: [NxdDataTelemetryStatExtraction](../tables/NxdDataTelemetryStatExtraction.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
