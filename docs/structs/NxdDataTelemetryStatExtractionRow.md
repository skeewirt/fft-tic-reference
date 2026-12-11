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
| <a id="event_definition"></a>`0x4` | event_definition | `int32` | V | Read in the code: Key of the TelemetryEventDefinition row whose events this extraction reads: the database looks it up in its event-definition table (sub_14009EB68) and files the extraction under that event. Stock rows use 7 (updateTrophy). Observed in the stock rows: 0 to 7, 2 distinct values. |
| <a id="match_property"></a>`0x8` | match_property | `int32` | V | Read in the code: Key of the TelemetryProperty an event must carry with the value match_value for this extraction to apply; its value_kind decides how match_value is read. Stock rows use 27 (trophyObjectId). Observed in the stock rows: 0 to 27, 2 distinct values. |
| <a id="unknown0c"></a>`0xC` | unknown0c | `int32` | ? | Not decoded. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="match_value"></a>`0x10` | match_value | `string (int32 offset)` | V | Read in the code: The value (as text) the match_property must have, parsed with that property's value_kind. Stock rows: '1001' to '1049', one per achievement stat. Observed in the stock rows: 50 distinct values, 1 empty. |
| <a id="value_property"></a>`0x14` | value_property | `int32` | V | Read in the code: Key of the TelemetryProperty whose value the extraction takes from the event. Stock rows use 26 (trophyProgressValue). Observed in the stock rows: 0 to 26, 2 distinct values. |
| <a id="telemetry_stat"></a>`0x18` | telemetry_stat | `int32` | V | Read in the code: Key of the TelemetryStat row the extracted value goes to: each stock row n sends trophyProgressValue to stat n (1001 to 1049), the stat that matches its match_value. Observed in the stock rows: 0 to 1049, 50 distinct values. |

## Referenced by

- Described by tables: [NxdDataTelemetryStatExtraction](../tables/NxdDataTelemetryStatExtraction.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

? 1 of 7 columns not decoded.
