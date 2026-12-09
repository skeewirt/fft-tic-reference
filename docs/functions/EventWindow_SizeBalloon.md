# EventWindow_SizeBalloon

- **Address:** `0x14013AB14`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventWindow_SizeBalloon(void *window, int side, void *balloon, int width, int height)`
- **Callers:** EventWindow_LayoutBalloon
- **Callees:** GUINode_SetSize, GUINode_SetPosition

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the size of a balloon root and, when the side is anchored, places it from its anchor and scale.

## Behavior

- V: GUINode_SetSize(balloon, width, height); when the byte at window + 1756 + 20 * side is set, it then places the balloon at the anchor (the dwords at +1760 / +1764) minus half its scaled size (the floats at +1768 / +1772).

## State touched

- Calls: [GUINode_SetSize](GUINode_SetSize.md), [GUINode_SetPosition](GUINode_SetPosition.md)

## Referenced by

- Called by: [EventWindow_LayoutBalloon](EventWindow_LayoutBalloon.md)

## Notes

Was sub_14013AB14.

## Open questions

None recorded.
