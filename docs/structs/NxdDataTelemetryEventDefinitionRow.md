# NxdDataTelemetryEventDefinitionRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.telemetry_event_definition table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="name"></a>`0x4` | name | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 8 distinct values, 1 empty. |
| <a id="unknown08"></a>`0x8` | unknown08 | `int32` | V | Read in the code: Copied into the event definition record beside its key (TelemetryEventDef_GetDescriptor -> descriptor +4); no reader was found. Stock: 1 to 6 on the activity events (activityStart ... activityPriorityChange), 17 on updateTrophy, which reads like a platform event code (I). Observed in the stock rows: 0 to 17, 8 distinct values. |
| <a id="telemetry_properties"></a>`0xC` | telemetry_properties | `int32[] {int32 offset; uint32 count}` | V | Read in the code: The TelemetryProperty keys an event of this definition carries: TelemetryEventDef_GetDescriptor appends each element of the array as a node of the definition's list; stock: updateTrophy = 27 trophyObjectId, 26 trophyProgressValue. Observed in the stock rows: 7 distinct values. |

## Referenced by

- Described by tables: [NxdDataTelemetryEventDefinition](../tables/NxdDataTelemetryEventDefinition.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
