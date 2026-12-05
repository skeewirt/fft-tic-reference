# NxdDataUISubtitlesRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 52 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_subtitles table (English text table; the other languages share the layout). The key is not stored in the row: it is in the file's entry index. Verdict: text.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="subtitle"></a>`0x8` | subtitle | `string (int32 offset)` | M | Measured over every stock row: The plain word for what the column holds. Observed in the stock rows: 65 distinct values, 598 empty. |
| <a id="time"></a>`0xC` | time | `float32` | V | Read in the code: The movie play time (seconds) at which the entry takes effect; a negative time makes the entry be skipped. Observed in the stock rows: -1 to 283.2, 543 distinct values. |
| <a id="ui_subtitles_timeline"></a>`0x10` | ui_subtitles_timeline | `int32` | V | Read in the code: The UISubtitlesTimeline row played on the subtitle screen when the entry takes effect; its component also receives the subtitle text (the row's own subtitle or the ScionLabels line). Observed in the stock rows: 0 to 20024, 24 distinct values. |
| <a id="ui_subtitles_timeline_2"></a>`0x14` | ui_subtitles_timeline_2 | `int32` | V | Read in the code: A second UISubtitlesTimeline row played when the entry takes effect; its component receives the speaker's name (Speaker row of the shown line). Observed in the stock rows: 0 to 4, 3 distinct values. |
| <a id="scion_labels"></a>`0x18` | scion_labels | `int32` | M | Measured over every stock row: Every value is a key of nxd.ScionLabels. Observed in the stock rows: 0 to 357479, 244 distinct values. |
| <a id="caption_action"></a>`0x1C` | caption_action | `int32` | V | Read in the code: Drives the situation caption during a movie: 8 shows the UISituationSubtitles caption named by the next two columns, any other non-zero value hides the caption (only when the game option byte g_ConfigData +23 is on); 0 = no change. Observed in the stock rows: 0 to 9, 3 distinct values. |
| <a id="ui_situation_subtitles"></a>`0x20` | ui_situation_subtitles | `int32` | V | Read in the code: First key of the UISituationSubtitles caption shown when caption_action is 8. Observed in the stock rows: 0 to 10110, 5 distinct values. |
| <a id="ui_situation_subtitles_2"></a>`0x24` | ui_situation_subtitles_2 | `int32` | V | Read in the code: Second key of the UISituationSubtitles caption shown when caption_action is 8. Observed in the stock rows: 0 to 2, 3 distinct values. |
| <a id="credit_action"></a>`0x28` | credit_action | `int32` | V | Read in the code: Drives the opening credits during a movie: 6 starts the UIOpCredit entry named by the next column, any other non-zero value ends it; 0 = no change. Observed in the stock rows: 0 to 7, 3 distinct values. |
| <a id="ui_op_credit"></a>`0x2C` | ui_op_credit | `int32` | V | Read in the code: The UIOpCredit key of the credit started or ended by credit_action. Observed in the stock rows: 0 to 1200, 22 distinct values. |
| <a id="play_voice"></a>`0x30` | play_voice | `uint8` | V | Read in the code: When non-zero, the voice of the ScionLabels line is played (a PanzerVoice) when the line is shown; 0 = text only. |

## Referenced by

- Described by tables: [NxdDataUISubtitles](../tables/NxdDataUISubtitles.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
