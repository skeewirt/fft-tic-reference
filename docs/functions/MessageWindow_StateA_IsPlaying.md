# MessageWindow_StateA_IsPlaying

- **Address:** `0x140138774`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool MessageWindow_StateA_IsPlaying(void *window, int nodeSel, int rowKey)`
- **Callers:** sub_140135F2C (EventMessage_ShowBalloon waits on it after the window is set up, near 0x1402230xx)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns whether the show state named by the animation row (row +4) is still playing on the message window.

## Behavior

- V: reads the row dword +4 (0x140138820) as a string offset, builds a UIName key from it and returns the found state's byte +105 (the 'playing' byte).
- V: the state is looked up on the node chosen by the second argument (72, 80 or 64 of the window object).

## Referenced by

- Appears in flows: [MessageBalloonShowHide](../flows/MessageBalloonShowHide.md)

## Open questions

None recorded.
