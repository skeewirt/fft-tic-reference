# MessageWindow_StateB_IsPlaying

- **Address:** `0x14013889C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool MessageWindow_StateB_IsPlaying(void *window, int nodeSel, int rowKey)`
- **Callers:** sub_140135F74 (EventMessage_ShowBalloon waits on it in the hide-wait loop, near 0x140223535)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns whether the hide state named by the animation row (row +8) is still playing on the message window.

## Behavior

- V: reads the row dword +8 (0x140138948) as a string offset, builds a UIName key and returns the found state's byte +105.
- V: the state is looked up on the node chosen by the second argument (72, 80 or 64 of the window object).

## Referenced by

- Appears in flows: [MessageBalloonShowHide](../flows/MessageBalloonShowHide.md)

## Open questions

None recorded.
