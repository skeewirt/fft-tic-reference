# MovieSubtitlePlayer

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The state of the movie subtitle player (the object at +72 of the movie screen object that MovieSubtitles_Step runs for): which UISubtitles set it plays, the next entry, the current line and the timeline steps it last started.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="subtitle_set"></a>`0x8` | subtitle_set | `int32` | V | The UISubtitles set (one per movie) the player walks. |
| <a id="next_index"></a>`0xC` | next_index | `int32` | V | Index of the next entry to start. |
| <a id="file_key"></a>`0x10` | file_key | `int32` | V | ScionFiles key of the current text line. |
| <a id="line_id"></a>`0x14` | line_id | `int32` | V | Line id of the current text line. |
| <a id="direct_text"></a>`0x18` | direct_text | `pointer` | V | The current direct subtitle string (UISubtitles +0x8). |
| <a id="panzer_text"></a>`0x20` | panzer_text | `pointer` | V | The open PanzerText of the current line. |
| <a id="text_step"></a>`0x28` | text_step | `int32` | V | UISubtitlesTimeline step for the text (UISubtitles +0x10). |
| <a id="speaker_step"></a>`0x2C` | speaker_step | `int32` | V | UISubtitlesTimeline step for the speaker name (UISubtitles +0x14). |
| <a id="caption_action"></a>`0x30` | caption_action | `int32` | V | Caption action; 8 shows a UISituationSubtitles caption. |
| <a id="caption_key"></a>`0x34` | caption_key | `int32` | V | First UISituationSubtitles key of the caption. |
| <a id="caption_key2"></a>`0x38` | caption_key2 | `int32` | V | Second UISituationSubtitles key of the caption. |
| <a id="credit_action"></a>`0x3C` | credit_action | `int32` | V | Credit action (start or end an opening credit entry). |
| <a id="credit_key"></a>`0x40` | credit_key | `int32` | V | UIOpCredit key of the credit entry. |
| <a id="timeline_flag"></a>`0x44` | timeline_flag | `uint8` | V | Passed to SubtitlesTimeline_Play: selects the row's +0x4 state name or the +0x10 alternative. |
| <a id="text_changed"></a>`0x45` | text_changed | `uint8` | V | Set when a new text was read. |
| <a id="play_voice"></a>`0x46` | play_voice | `uint8` | V | Play the line's voice (UISubtitles +0x30). |

## Behavior

- V: MovieSubtitles_Step copies an entry's fields (MovieSubtitles_ReadEntry) into these members and reacts to the ones that changed.

## Referenced by

- Written by: [MovieSubtitles_Step](../functions/MovieSubtitles_Step.md)

## Notes

Only the members the step reads or writes are listed.

## Open questions

None recorded.
