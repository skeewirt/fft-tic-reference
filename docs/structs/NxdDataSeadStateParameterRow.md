# NxdDataSeadStateParameterRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.sead_state_parameter table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="state_value"></a>`0x8` | state_value | `int32` | V | Read in the code: Integer parameter value converted to float and set on the sound manager as the value of the 'enhanced_event_state' / 'enhanced_battle_state' state when the row's key is selected. Observed in the stock rows: 0 to 11, 12 distinct values. |

## Referenced by

- Described by tables: [NxdDataSeadStateParameter](../tables/NxdDataSeadStateParameter.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
