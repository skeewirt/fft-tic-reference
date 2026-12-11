# MessageWindowAnimation_DurationFrames

- **Address:** `0x14013624C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `float MessageWindowAnimation_DurationFrames(void *widget, int rowKey)`
- **Callers:** EventMessage_ShowBalloon (0x140223059), sub_1402DA018 (0x1402DA573)
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the length of a message window's show / hide animation, in frames, from the MessageWindowAnimationType row of the window's animation key.

## Behavior

- V: reads the row's float at +0x10 (the duration column, 0x1401362DB) and returns it multiplied by 60.0; the row is fetched from table 245 through the cached table pointer qword_143CDA468.
- V: returns 0 when the widget is not ready, the window object is null or the row is missing.
- V: both callers drain the returned value by 1.0 per frame in a wait loop ( EventMessage_ShowBalloon (near 0x140223537) and sub_1402DA018 (0x1402DA561)), so the column is the animation length in seconds at 60 frames per second.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Appears in flows: [MessageBalloonShowHide](../flows/MessageBalloonShowHide.md)
- Observed behaviours: [RenderPresentationTablesNeverHoldTheirKey](../behaviors/RenderPresentationTablesNeverHoldTheirKey.md)

## Open questions

None recorded.
