# NxdDataTelemetryStatRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 32 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.telemetry_stat table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="name"></a>`0x4` | name | `string (int32 offset)` | V | Read in the code: The stat's name on the platform: when a stat changes, the telemetry platform layer asks for this name (accessor slot +192) and passes it with the new value to SteamUserStats GetStat / SetStat, which raises the Steam stat only when the new value is higher. Observed in the stock rows: 51 distinct values, 2 empty. |
| <a id="value_type"></a>`0x8` | value_type | `int32` | V | Read in the code: Value type of the stat: 1 int32, 2 int64, 3 uint32, 4 uint64, 5 float, 6 double (sub_1400A0FCC maps it to the telemetry property kind used to parse start_value and the two optional values). Stock stats use 4. Observed in the stock rows: 0 to 4, 2 distinct values. |
| <a id="unknown0c"></a>`0xC` | unknown0c | `int32` | ? | Not decoded. Observed in the stock rows: 0 to 2, 2 distinct values. |
| <a id="unknown10"></a>`0x10` | unknown10 | `string (int32 offset)` | V | Read in the code: An optional value string of the stat's value_type: the telemetry database parses it when it is not empty and keeps it in the stat's definition record. Stock rows leave it empty; what the stat does with it is not established. Observed in the stock rows: empty in every row. |
| <a id="unknown14"></a>`0x14` | unknown14 | `string (int32 offset)` | V | Read in the code: A second optional value string of the stat's value_type, parsed the same way as unknown10 when not empty. Stock rows leave it empty; its use is not established. Observed in the stock rows: empty in every row. |
| <a id="start_value"></a>`0x18` | start_value | `string (int32 offset)` | V | Read in the code: The stat's starting value, as text, parsed with the stat's value_type when the telemetry database is built (stock rows: '0'). Observed in the stock rows: 2 distinct values, 2 empty. |
| <a id="unknown1c"></a>`0x1C` | unknown1c | `int32` | ? | Not decoded. Observed in the stock rows: 0 in every row. |

## Referenced by

- Described by tables: [NxdDataTelemetryStat](../tables/NxdDataTelemetryStat.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

? 2 of 8 columns not decoded.
