# MessageWindow_SwitchAnimationState

- **Address:** `0x140138084`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void MessageWindow_SwitchAnimationState(void *window, int hide, int rowKey)`
- **Callers:** sub_140135DFC (0x140135DFC), which passes the window object at its first argument's slot 8
- **Callees:** MessageWindow_GetStateNames, GUINode_FindState, sub_1400F6148

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stops one of the two animation states a MessageWindowAnimationType row names and plays the other: the show state or the hide state of the message window.

## Behavior

- V: gated by the row byte +0x18 (the animate column, 0x140138130): 0 means only the render-queue helper sub_1400F6148 runs and no state changes.
- V: otherwise MessageWindow_GetStateNames builds the two state names from the row's +4 and +8 string offsets; with its second argument non-zero it stops the +4 state and plays the +8 state, with 0 it stops the +8 state and plays the +4 state.
- V: the state is found with GUINode_FindState on the node chosen by the argument (offset 72, 80 for 1, 64 for 2 of the window object).

## State touched

- Calls: [MessageWindow_GetStateNames](MessageWindow_GetStateNames.md), [GUINode_FindState](GUINode_FindState.md), [sub_1400F6148](sub_1400F6148.md)

## Referenced by

- Appears in flows: [MessageBalloonShowHide](../flows/MessageBalloonShowHide.md), [MessageBalloonShowHide](../flows/MessageBalloonShowHide.md)

## Open questions

None recorded.
