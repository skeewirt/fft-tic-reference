# EventWindow_ShowChoiceCursor

- **Address:** `0x140136654`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventWindow_ShowChoiceCursor(UIAgent *agent)`
- **Callers:** EventMessage_Task, EventMessage_Scripted, EventWindow_ChoiceInput
- **Callees:** sub_1400F5828, UIAgentCursor_Show

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the finger cursor of the UI over the event window's focused option.

## Behavior

- V: reads the window object at agent +64 and runs only when it is set and sub_1400F5828(window + 48, 6, 0, 0) is true.
- V: takes the cursor agent `*(*(qword_143CD9DA8 + 16) + 8)`; when the agent has no menu at +64, or that menu's object at +24 is null, or its byte +74 equals the test value, it calls UIAgentCursor_Show on the cursor agent and clears the agent's byte +132 when set.
- V: called after EventWindow_FocusChoiceOption by the classic choice loops every frame and by EventWindow_ChoiceInput once per choice (window byte +166).
- V (seen live 2026-11-09 and 2026-12-09): during a choice the finger cursor is drawn and an ordinary balloon has none; the finger follows the focused option node.

## State touched

- Calls: [UIAgentCursor_Show](UIAgentCursor_Show.md)

## Referenced by

- Called by: [EventMessage_Scripted](EventMessage_Scripted.md), [EventMessage_Task](EventMessage_Task.md), [EventWindow_ChoiceInput](EventWindow_ChoiceInput.md)
- Observed behaviours: [StoryChoiceBalloon](../behaviors/StoryChoiceBalloon.md)

## Notes

Was sub_140136654.

## Open questions

? what sub_1400F5828 tests with argument 6 (a window state).
