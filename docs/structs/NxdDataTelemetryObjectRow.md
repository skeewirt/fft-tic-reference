# NxdDataTelemetryObjectRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.telemetry_object table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="name"></a>`0x8` | name | `string (int32 offset)` | V | Read in the code: The object's text; the object lookup returns this string as the object and the list builder refuses an object whose string is empty, so this is the string a telemetry event carries for an object-valued property. Observed in the stock rows: 74 distinct values, 36 empty. |
| <a id="kind"></a>`0xC` | kind | `int32` | M | Measured over every stock row: Kind of telemetry object, 1 activities, 2 tasks, 4 sub-categories; code: the accessor lists only rows where it is not 0. Observed in the stock rows: 0 to 4, 4 distinct values. |
| <a id="telemetry_object"></a>`0x10` | telemetry_object | `int32` | M | Measured over every stock row: Key of another TelemetryObject row, the parent: each task names its activity (Task_Prologue_001 -> 10 Activity_Prologue) and each activity names 1 (SubCategory_MainQuest). TelemetryObject_GetDescriptor copies it to descriptor +0x10; its consumer was not read. Observed in the stock rows: 0 to 75, 7 distinct values. |

## Referenced by

- Described by tables: [NxdDataTelemetryObject](../tables/NxdDataTelemetryObject.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
