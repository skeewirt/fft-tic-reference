# MovieSubtitleStepPerFrame

- **Kind:** flow
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the subtitles of a movie are started from the UISubtitles rows while the movie plays.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 time"></a>1 time | [MovieSubtitles_Step](../functions/MovieSubtitles_Step.md) | V | Reads the movie's play time from the movie player manager; walks the entries from the next index, skipping negative times. |
| <a id="2 read"></a>2 read | [MovieSubtitles_ReadEntry](../functions/MovieSubtitles_ReadEntry.md) | V | Reads an entry whose time has come into the player's record; a label is resolved through ScionLabel_Resolve. |
| <a id="3 text"></a>3 text | [SubtitlesTimeline_Play](../functions/SubtitlesTimeline_Play.md) | V | Plays the timeline step of the text and of the speaker name; SubtitlesTimeline_SetText sets a direct string, or the Panzer line's text and the Speaker's name are set. |
| <a id="4 voice"></a>4 voice | [PanzerText_PlayLineVoice](../functions/PanzerText_PlayLineVoice.md) | V | Plays the line's voice when the entry asks for it. |
| <a id="5 caption and credit"></a>5 caption and credit | [MovieSubtitles_Caption](../functions/MovieSubtitles_Caption.md) | V | A caption action shows or hides the situation caption; a credit action starts or ends an opening credit entry (OpeningCredit_Start / OpeningCredit_End). |

## Open questions

None recorded.
