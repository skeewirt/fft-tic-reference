# NxdDataVoicePatternSituationRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.voice_pattern_situation table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="user_situation"></a>`0x8` | user_situation | `int32` | M | Measured over every stock row: Every value is a key of nxd.UserSituation. Observed in the stock rows: 0 to 40014, 18 distinct values. |
| <a id="voice_pattern"></a>`0xC` | voice_pattern | `int32` | V | Read in the code: The voice pattern id (VoicePattern key) a character takes while the row's user_situation holds. Observed in the stock rows: 0 to 66, 17 distinct values. |
| <a id="forced"></a>`0x10` | forced | `uint8` | V | Read in the code: When set, and the caller of Unit_GetVoicePatternId asks with its third argument, this row is taken at once without its user_situation test (the set is walked from the last row down). |

## Referenced by

- Described by tables: [NxdDataVoicePatternSituation](../tables/NxdDataVoicePatternSituation.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
