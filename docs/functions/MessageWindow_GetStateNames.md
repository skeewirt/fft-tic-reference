# MessageWindow_GetStateNames

- **Address:** `0x14013AD68`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void MessageWindow_GetStateNames(void *window, int rowKey, const char **showName, const char **hideName)`
- **Callers:** MessageWindow_SwitchAnimationState
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resolves a MessageWindowAnimationType row to the two state-name strings it holds.

## Behavior

- V: returns the string at row +4 offset in the first output (show state) and the string at row +8 offset in the second (hide state); the strings are stored relative to the row.

## Referenced by

- Called by: [MessageWindow_SwitchAnimationState](MessageWindow_SwitchAnimationState.md)

## Open questions

None recorded.
