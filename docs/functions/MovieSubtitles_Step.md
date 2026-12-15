# MovieSubtitles_Step

- **Address:** `0x1401810F4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void MovieSubtitles_Step(void *player)`
- **Callers:** sub_140180FF0 (through the player's vtable, object +72)
- **Callees:** MovieSubtitles_ReadEntry, SubtitlesTimeline_Play, SubtitlesTimeline_SetText, MovieSubtitles_Caption, sub_1401C06F8, sub_1401C1124, PanzerText_Open, PanzerText_PlayLineVoice, sub_1403D4534, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The per-frame step of the movie subtitle player: starts every subtitle entry whose time has come and reacts to the fields that changed.

## Behavior

- V: the play time is the f32 at +0x5B8 of the movie player manager (qword_143CD9C28). Entries are walked from the player's next index (+0xC); entries with a negative time are skipped; an entry whose time <= the play time is copied into the player and the index moves on.
- V: then it reacts to changed fields: the text and speaker timeline steps (+0x28 / +0x2C) -> SubtitlesTimeline_Play; the caption action (+0x30) -> MovieSubtitles_Caption; the credit action (+0x3C / +0x40) -> sub_1401C06F8 (start the opening credit entry, value 6) or sub_1401C1124 (end it).
- V: a new direct subtitle string -> SubtitlesTimeline_SetText(ui, +0x28, text).
- V: a new ScionLabels line -> PanzerText_Open; its text goes into the +0x28 component and the Speaker (table 26) name (line +0xC -> Speaker row +0x4) into the +0x2C component; PanzerText_PlayLineVoice runs when +0x46 is set.
- V (2026-12-15, C5.6): the 9 English PZD files in nxd/text/movie (274 lines) map through ScionFiles/ScionLabels to UISubtitles-en sets: movie0020->20, movie0040->19, movie0060->1, movie0070->2, movie0080->3, movie0090->4, movie0100->5, movie0110->6, movie0120->7. The line voice paths sound/voice/movie/... name no installed files; UISubtitles.play_voice (+0x30) is the flag that reaches PanzerText_PlayLineVoice.

## State touched

- Calls: [MovieSubtitles_ReadEntry](MovieSubtitles_ReadEntry.md), [SubtitlesTimeline_Play](SubtitlesTimeline_Play.md), [SubtitlesTimeline_SetText](SubtitlesTimeline_SetText.md), [MovieSubtitles_Caption](MovieSubtitles_Caption.md), [PanzerText_Open](PanzerText_Open.md), [PanzerText_PlayLineVoice](PanzerText_PlayLineVoice.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_MoviePlayerManager](../globals/g_MoviePlayerManager.md), [g_SpeakerTable](../globals/g_SpeakerTable.md)
- Writes: [MovieSubtitlePlayer](../structs/MovieSubtitlePlayer.md)

## Referenced by

- Appears in flows: [MovieSubtitleStepPerFrame](../flows/MovieSubtitleStepPerFrame.md)
- Observed behaviours: [MovieSoundBanks](../behaviors/MovieSoundBanks.md)

## Notes

The database name of this address is a wrong library name; the sheet name is ours. See the structure MovieSubtitlePlayer.

## Open questions

? the time unit of the f32 play time (seconds is I).
