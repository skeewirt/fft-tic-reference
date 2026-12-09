# EventWindow_FocusChoiceOption

- **Address:** `0x1401365AC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `char EventWindow_FocusChoiceOption(UIAgent *agent, unsigned side, unsigned size, int option)`
- **Callers:** EventMessage_Task (two sites), EventMessage_Scripted (two sites), EventWindow_OnOptionEvent (two sites), EventWindow_ChoiceInput
- **Callees:** EventWindow_SideRecord, GUICore_FocusNode

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the input focus to one option node of the event window: the node the pad cursor and the finger point at.

## Behavior

- V: first calls virtual slot +16 of the agent (a readiness test); nothing else happens when it returns false.
- V: reads the window object pointer at agent +64 and does nothing when it is null.
- V: EventWindow_SideRecord(window, side, size) returns the address of one of six 152-byte sub-blocks of the window object: side 1 selects the blocks at +656 / +808 / +960, any other side the blocks at +128 / +280 / +432, and size 0 / 1 / 2 picks the first, second or third of its triple (any other size value gives the first).
- V: only option values 0 and 1 are acted on (the test is unsigned below 2); a larger value leaves the function without a focus change.
- V: the option node is the pointer stored in the chosen sub-block at +136 + 8 * option, or at +120 + 8 * option when the language record exists and its field at +8 is 0 (Japanese); with no language record the +136 layout is used. EventWindow_BindNodes stores the text components' `ButtonCollision00` / `ButtonCollision01` nodes there.
- V: clears byte +132 of the cursor agent (`*(*(qword_143CD9DA8 + 16) + 8)`) when it is set, calls GUICore_FocusNode(option node), then clears byte +557 of that node.
- V: returns the focus call's result; the other branches return the readiness result or the sub-block address.
- V: the classic message loops (EventMessage_Task, EventMessage_Scripted) call it every frame of their choice loop; in the Enhanced build the choice is run by EventWindow_ChoiceInput, which calls it when the cursor moves (seen live 2026-12-09: no call while the cursor stood still).
- V (seen live 2026-11-09 and 2026-12-09): the focused widget during a choice is the event window, and a choice whose text has three options shows them all but the finger stays on the second line for cursor 2: only the two nodes exist.
- ?: what the +557 byte of an option node means (it is cleared right after the focus call).

## State touched

- Calls: [EventWindow_SideRecord](EventWindow_SideRecord.md), [GUICore_FocusNode](GUICore_FocusNode.md)

## Referenced by

- Called by: [EventMessage_Scripted](EventMessage_Scripted.md), [EventMessage_Task](EventMessage_Task.md), [EventWindow_ChoiceInput](EventWindow_ChoiceInput.md), [EventWindow_OnOptionEvent](EventWindow_OnOptionEvent.md)
- Observed behaviours: [StoryChoiceBalloon](../behaviors/StoryChoiceBalloon.md)

## Notes

Was sub_1401365AC (hand-written sheet of 2026-11-09, proposed name kept).

## Open questions

? the meaning of node byte +557.
