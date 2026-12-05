# NxdDataUnitVoiceRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.unit_voice table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="unit_voice"></a>`0x8` | unit_voice | `int32` | V | Read in the code: The UnitVoice row whose cue is played instead when the speaker's voice pattern has alternate_lines set (VoicePattern +0x14); 0 = no replacement. Observed in the stock rows: 0 to 2, 2 distinct values. |
| <a id="cue"></a>`0xC` | cue | `int32` | V | Read in the code: The cue number played from the speaker's unit voice bank (VoicePattern +0x10). Observed in the stock rows: -1 to 80, 10 distinct values. |
| <a id="chance"></a>`0x10` | chance | `int32` | V | Read in the code: The chance in percent (capped at 100) that the line is spoken; ignored (100) when the request forces the line. Observed in the stock rows: 100 in every row. |
| <a id="unknown14"></a>`0x14` | unknown14 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="delay"></a>`0x18` | delay | `float32` | V | Read in the code: The delay in seconds before the cue plays; ignored (0) when the request asks for no delay. Observed in the stock rows: 0 to 1.5, 7 distinct values. |

## Referenced by

- Described by tables: [NxdDataUnitVoice](../tables/NxdDataUnitVoice.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
