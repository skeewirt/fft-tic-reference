# NxdDataFacilityVoicePatternRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.facility_voice_pattern table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="path"></a>`0x8` | path | `string (int32 offset)` | M | Measured over every stock row: File paths. Observed in the stock rows: 7 distinct values, 1 empty. |
| <a id="lines"></a>`0xC` | lines | `struct[] {int32 offset; uint32 count}` | V | Read in the code: The per-row list of candidate voice lines: of each 16-byte entry the game reads +4 (the line value carried into the new voice entry) and +8 (its weight, clamped to 100, checked against a 0..99 random roll); the two strings in the entry are not read. Observed in the stock rows: 7 distinct values. |

## Referenced by

- Described by tables: [NxdDataFacilityVoicePattern](../tables/NxdDataFacilityVoicePattern.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
