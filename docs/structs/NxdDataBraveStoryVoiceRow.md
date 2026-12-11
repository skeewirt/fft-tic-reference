# NxdDataBraveStoryVoiceRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.brave_story_voice table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="scion_labels"></a>`0x8` | scion_labels | `int32` | M | Measured over every stock row: Every value is a key of nxd.ScionLabels. Observed in the stock rows: 0 to 357420, 34 distinct values. |
| <a id="voice_delay"></a>`0xC` | voice_delay | `float32` | V | Read in the code: Delay in seconds before the line's voice is started: 0 starts it on the first update, a positive value is loaded into the battle-message timer at object +28 and the voice starts when the timer counts down to 0. Observed in the stock rows: 0 to 0.5, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataBraveStoryVoice](../tables/NxdDataBraveStoryVoice.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
