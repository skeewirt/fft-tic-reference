# StatusScreen_HandleInput

- **Address:** `0x140124DEC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void StatusScreen_HandleInput(void *screen)`
- **Callers:** sub_1400ED17C
- **Callees:** GUICore_FocusNode, Input_IsActionHeld, Input_TestAction, sub_1400F4BCC, sub_1400F6DD4, sub_1401251E8, sub_140125414, sub_1401265DC, sub_14012713C, sub_140152494, sub_1401D78C0, sub_140295D2C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads the status screen's input; the part read here is the skin cycle.

## Behavior

- V: when the skin list has a second entry (word +8706 != -1, the empty marker) and input action 0x8A is pressed: the index +8712 = (index + 1) % 4, wrapping to 0 on an empty entry; result 1108; UI event 139 with (screen +7268, skin word).
- ?: the other inputs were not read.

## State touched

- Calls: [GUICore_FocusNode](GUICore_FocusNode.md), [Input_IsActionHeld](Input_IsActionHeld.md), [Input_TestAction](Input_TestAction.md), [sub_1400F4BCC](sub_1400F4BCC.md), [sub_1400F6DD4](sub_1400F6DD4.md)

## Referenced by

- Appears in flows: [CharacterSkinToPalette](../flows/CharacterSkinToPalette.md)
- Observed behaviours: [CharacterSkinChoiceOnTheStatusScreen](../behaviors/CharacterSkinChoiceOnTheStatusScreen.md)

## Notes

Part read only (the skin cycle).

## Open questions

? every input other than action 0x8A.
