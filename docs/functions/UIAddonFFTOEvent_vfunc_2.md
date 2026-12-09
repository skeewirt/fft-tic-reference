# UIAddonFFTOEvent_vfunc_2

- **Address:** `0x140137B80`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `char UIAddonFFTOEvent_vfunc_2(void *window, void *node, int *event)`
- **Callers:** Through the UIAddonFFTOEvent vtable (0x1407111D8)
- **Callees:** UIAddon_OnEventBase, Input_TestAction, UIName_Key, GUINode_FindState, GUINode_PlayStateAtFrameEx, sub_14013ABCC, sub_14013AD2C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The event window's UI event handler: hides and shows its balloons, and passes its option nodes' focus and press events to the event agent.

## Behavior

- V: event 4: while byte +1821 is set and no confirm window is open, sets byte +1820 when the action at +1816 is pressed.
- V: event 0xC (focus) and 0x10 (press) on a node of kind 3: the node's number (+548) is taken only when it is 100..101 or 200..201 (the number minus 100, or minus 200, compared with 1: eight such tests); the option is the number minus 100 or 200, and the agent's slot +48 (EventWindow_OnOptionEvent) is called with kind 1 for event 0xC and kind 0 for event 0x10.
- V: event 0x27 (a state ended): Hide states of the two balloons reset their fields and Show states start their Loop state.
- I: so an option node numbered past 101 / 201 is ignored by the window; the game's layout has two per text component.

## State touched

- Calls: [UIAddon_OnEventBase](UIAddon_OnEventBase.md), [Input_TestAction](Input_TestAction.md), [UIName_Key](UIName_Key.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayStateAtFrameEx](GUINode_PlayStateAtFrameEx.md)

## Referenced by

- Observed behaviours: [StoryChoiceBalloon](../behaviors/StoryChoiceBalloon.md)

## Notes

The name comes from the class's vtable.

## Open questions

? the UI events 0xC and 0x10 by name (read here from what the handler does with them: 0xC reaches the hover index, 0x10 the press index).
