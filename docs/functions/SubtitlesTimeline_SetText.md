# SubtitlesTimeline_SetText

- **Address:** `0x1401816FC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SubtitlesTimeline_SetText(void *ui, int step, const char *text)`
- **Callers:** MovieSubtitles_Step, SubtitlesTimeline_Play
- **Callees:** GUITextNode_SetTextExpandedTemp, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the text of the subtitle component a UISubtitlesTimeline row names.

## Behavior

- V: UISubtitlesTimeline row `step`; the text node is at ui +688 + 8 * (row +0xC); GUITextNode_SetTextExpandedTemp(node, text or "").
- V: the text node is at ui + 8 * (row +0xC) + 688 (0x140181776); the movie subtitle step is the caller.

## State touched

- Calls: [GUITextNode_SetTextExpandedTemp](GUITextNode_SetTextExpandedTemp.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_UISubtitlesTimelineTable](../globals/g_UISubtitlesTimelineTable.md)

## Referenced by

- Called by: [MovieSubtitles_Step](MovieSubtitles_Step.md), [SubtitlesTimeline_Play](SubtitlesTimeline_Play.md)

## Open questions

None recorded.
