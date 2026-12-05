# MovieSubtitles_Caption

- **Address:** `0x140181914`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void MovieSubtitles_Caption(void *ui, int action, int a3, int a4)`
- **Callers:** MovieSubtitles_Step
- **Callees:** EventNode_SetFromTable224, EventNode_PlayShow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows or hides the situation caption of a movie.

## Behavior

- V: action 8 -> EventNode_SetFromTable224(node, a3, a4) and EventNode_PlayShow; else, when the byte at g_ConfigData +23 is non-zero, sub_14013BAD0 plays the 'Hide' state on the node.

## State touched

- Calls: [EventNode_SetFromTable224](EventNode_SetFromTable224.md), [EventNode_PlayShow](EventNode_PlayShow.md)

## Referenced by

- Appears in flows: [MovieSubtitleStepPerFrame](../flows/MovieSubtitleStepPerFrame.md)
- Called by: [MovieSubtitles_Step](MovieSubtitles_Step.md)

## Open questions

? what g_ConfigData +23 is (it gates the hide).
