# SubtitlesTimeline_Play

- **Address:** `0x1401817A4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SubtitlesTimeline_Play(void *ui, int step, int flag)`
- **Callers:** MovieSubtitles_Step
- **Callees:** SubtitlesTimeline_SetText, GUINode_FindState, GUINode_PlayState, UIName_Key, UIName_ReleaseKey, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays one step of the subtitle timeline on a subtitle component: optionally clears the text, then plays the state the row names.

## Behavior

- V: UISubtitlesTimeline (table 142) row `step`: the component is row +0xC (node at ui +48 + 8 * component); when the row byte +0x14 is set the component's text is cleared first (SubtitlesTimeline_SetText with an empty string).
- V: the state name is row +0x4, or row +0x10 when flag == 0 and that string is non-empty; the state is played on the component.

## State touched

- Calls: [SubtitlesTimeline_SetText](SubtitlesTimeline_SetText.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_UISubtitlesTimelineTable](../globals/g_UISubtitlesTimelineTable.md)

## Referenced by

- Appears in flows: [MovieSubtitleStepPerFrame](../flows/MovieSubtitleStepPerFrame.md)
- Called by: [MovieSubtitles_Step](MovieSubtitles_Step.md)

## Open questions

None recorded.
