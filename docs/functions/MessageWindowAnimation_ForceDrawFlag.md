# MessageWindowAnimation_ForceDrawFlag

- **Address:** `0x1401362F8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool MessageWindowAnimation_ForceDrawFlag(void *widget, int rowKey)`
- **Callers:** EventMessage_ShowBalloon (0x140222DAA), sub_1402DA018 (0x1402DA57D)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns whether the animation row asks the text loop to flush the render queue before the next text step.

## Behavior

- V: returns 1 when the row byte +0x19 (the force_draw column, 0x140136387) is non-zero, else 0.
- V: the balloon text loop ORs the result into the same flag as the fast-forward mode: a non-zero result takes the render-queue drain branch (EventMessage_ShowBalloon 0x140222DB4 -> 0x140222E5C, sub_1402DA018 0x1402DA57D).
- ?: whether the flag changes only what is drawn or also the timing of the text.

## Referenced by

- Appears in flows: [MessageBalloonShowHide](../flows/MessageBalloonShowHide.md)

## Open questions

None recorded.
