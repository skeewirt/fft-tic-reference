# EventBalloon_MeasureWidth

- **Address:** `0x140221C00`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventBalloon_MeasureWidth(int64_t a1, int64_t a2, int64_t a3, uint32_t a4)`
- **Callers:** EventMessage_ShowBalloon
- **Callees:** EventText_GetLine, EventRef_ResolveSlot, SceneObject_FindBySlot, Unit_ScreenSpan

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Works out the width of an event balloon.

## Behavior

- V: measures the current line and every line of its page group, each fetched with EventText_GetLine, and keeps the widest between the minimum (+1744) and maximum (+1748) of the window part.
- V: the text goes through the tag formatter.

## State touched

- Calls: [EventText_GetLine](EventText_GetLine.md), [EventRef_ResolveSlot](EventRef_ResolveSlot.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [Unit_ScreenSpan](Unit_ScreenSpan.md)

## Open questions

? the clamp values, and whether a text wider than the maximum wraps.
