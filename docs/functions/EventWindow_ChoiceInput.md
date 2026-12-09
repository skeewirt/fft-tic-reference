# EventWindow_ChoiceInput

- **Address:** `0x140136DB8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `char EventWindow_ChoiceInput(void *window, uint32_t buttons, uint16_t buttons2, int *answer)`
- **Callers:** EventMessage_ShowBalloon, sub_1402DA018
- **Callees:** Input_TestAction, sub_1400F4BCC, sub_140136D30, sub_140139840, sub_140135E40, sub_1401DB4E4, ConfirmWindow_SetDialog, ConfirmWindow_ShowHide, sub_140138428, sub_1401384EC, EventWindow_FocusChoiceOption, EventWindow_ShowChoiceCursor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One frame of a waiting choice in the event window: moves the cursor with up / down, takes a hover or a press on an option node, and on confirm reports the answer.

## Behavior

- V: works in three states (window byte +164). State 0 is the choice itself; states 1 and 2 run a confirm window (ConfirmWindow_SetDialog with dialog 161) when byte +185 names an option that needs one and the cursor is on it.
- V: in state 0, action 0x21 (up, mask 0x1000) moves the cursor (+132) one up unless it is on the first option (+144); action 0x22 (down, mask 0x4000) one down unless it is on the last option (+148).
- V: a hover index at +136 or a press index at +140 (written by EventWindow_OnOptionEvent, -1 when none) replaces the cursor with that index plus the first option and is reset to -1.
- V: action 0x1A (confirm, mask 0x20) or a press index ends the choice: it plays sound 0x59 and returns 1 with *answer = 0 (the caller then writes the cursor minus the first option to event variable 24); a cursor move alone plays sound 0x5B.
- V: at the end of state 0, when the cursor moved or the window was not yet focused (byte +166 clear), it calls EventWindow_FocusChoiceOption(window, +156, +160, cursor) and, the first time, EventWindow_ShowChoiceCursor.
- V (seen live 2026-12-09): with a three-line choice the cursor field reached 2 with two DOWN presses, but a confirm then wrote 1: the focus had stayed on option node 01 and the press index it reported (1) replaced the cursor.

## State touched

- Calls: [Input_TestAction](Input_TestAction.md), [sub_1400F4BCC](sub_1400F4BCC.md), [ConfirmWindow_SetDialog](ConfirmWindow_SetDialog.md), [ConfirmWindow_ShowHide](ConfirmWindow_ShowHide.md), [EventWindow_FocusChoiceOption](EventWindow_FocusChoiceOption.md), [EventWindow_ShowChoiceCursor](EventWindow_ShowChoiceCursor.md)

## Referenced by

- Called by: [EventMessage_ShowBalloon](EventMessage_ShowBalloon.md)
- Observed behaviours: [StoryChoiceBalloon](../behaviors/StoryChoiceBalloon.md)

## Notes

Was sub_140136DB8.

## Open questions

? what byte +185 marks (an option that asks for confirmation) and which lines set it; ? what sub_140136D30 and sub_140135E40 do.
