# NxdDataBGMTransitionRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.bgm_transition table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="sound_enhanced"></a>`0x8` | sound_enhanced | `int32` | M | Measured over every stock row: Every value is a key of nxd.SoundEnhanced. Observed in the stock rows: 0 to 239, 10 distinct values. |
| <a id="hold_seconds"></a>`0xC` | hold_seconds | `float32` | V | Read in the code: A countdown, in the same seconds unit as the UI fade and the pause timer (same frame expression), on the oldest entry of the sound manager's transition list. When it expires the transition's music is replaced by sound id 127 on slot 1 and the entry's armed flag clears. Observed in the stock rows: 0.5 to 1.5, 2 distinct values. |
| <a id="restore_seconds"></a>`0x10` | restore_seconds | `float32` | V | Read in the code: A countdown in seconds that holds the music a mode-1 transition put on slots 1 and 2; when it expires the slot and sound id that were current before the transition are restored, i.e. it is the length of a temporary music insert. Observed in the stock rows: 0.5 in every row. |

## Referenced by

- Described by tables: [NxdDataBGMTransition](../tables/NxdDataBGMTransition.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
