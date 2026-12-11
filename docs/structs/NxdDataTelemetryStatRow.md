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
| <a id="update_mode"></a>`0xC` | update_mode | `int32` | V | Read in the code: How an extracted value changes the stat (sub_1400A0EB0): 1 replace, 2 replace only when the new value is higher (keep the highest), 3 replace only when it is lower (keep the lowest), 4 add, 5 the property's step method (does nothing for the numeric kinds). Stock: 2. Observed in the stock rows: 0 to 2, 2 distinct values. |
| <a id="max_value"></a>`0x10` | max_value | `string (int32 offset)` | V | Read in the code: Optional upper limit of the stat, as text in the stat's value_type: after each update the stat is cut down to it when it is higher (sub_1400A0EB0). Empty = no limit (all stock rows). Observed in the stock rows: empty in every row. |
| <a id="min_value"></a>`0x14` | min_value | `string (int32 offset)` | V | Read in the code: Optional lower limit of the stat, as text in the stat's value_type: after each update the stat is raised to it when it is lower (sub_1400A0EB0). Empty = no limit (all stock rows). Observed in the stock rows: empty in every row. |
| <a id="start_value"></a>`0x18` | start_value | `string (int32 offset)` | V | Read in the code: The stat's starting value, as text, parsed with the stat's value_type when the telemetry database is built (stock rows: '0'). Observed in the stock rows: 2 distinct values, 2 empty. |
| <a id="unknown1c"></a>`0x1C` | unknown1c | `int32` | V | Read in the code: Only its second byte (+0x1D) is read: the stat accessor copies it into the stat record (+0x0C); no code reads it there. Stock rows hold 0. Observed in the stock rows: 0 in every row. |

## Referenced by

- Described by tables: [NxdDataTelemetryStat](../tables/NxdDataTelemetryStat.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
