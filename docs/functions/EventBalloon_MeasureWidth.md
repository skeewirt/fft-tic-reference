# EventBalloon_MeasureWidth

- **Address:** `0x140221C00`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventBalloon_MeasureWidth(int64_t a1, int64_t a2, int64_t a3, uint32_t a4)`
- **Callers:** EventMessage_ShowBalloon
- **Callees:** MessageGroup_FindByLine, EventBalloon_FaceOfUnit, EventText_GetLine, EventRef_ResolveSlot, SceneObject_FindBySlot, Unit_ScreenSpan

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Works out the width of an event balloon.

## Behavior

- V: measures the current line and every line of its page group, each fetched with EventText_GetLine, and keeps the widest between the minimum (+1744) and maximum (+1748) of the window part.
- V: the text goes through the tag formatter.
- V (2026-12-28): the lines come from MessageGroup_FindByLine. A line that is in no group leaves the text's width at 0, so the balloon is as wide as its frame and portrait alone (+1736 / +1740 of the window part) and the text runs down it one letter a line (seen live with a line number an event script had worked out while it ran).

## State touched

- Calls: [MessageGroup_FindByLine](MessageGroup_FindByLine.md), [EventBalloon_FaceOfUnit](EventBalloon_FaceOfUnit.md), [EventText_GetLine](EventText_GetLine.md), [EventRef_ResolveSlot](EventRef_ResolveSlot.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [Unit_ScreenSpan](Unit_ScreenSpan.md)

## Open questions

? the clamp values, and whether a text wider than the maximum wraps.
