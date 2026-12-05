# MenuButtonLeft_StepCursor

- **Address:** `0x1402ABF9C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MenuButtonLeft_StepCursor(void *menu_if, int step, bool wrap)`
- **Callers:** vtable 0x140716978 slot 3
- **Callees:** GUICore_FocusNode

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Slot 3 of the left menu buttons' menu interface: moves the cursor by a step.

## Behavior

- V: the argument is the interface at gadget +16, so its +388 / +392 are the gadget's cursor (+404) and button count (+408) and its +312 + 24 x i the gadget's button slots (+328 + 24 x i).
- V: cursor + step wraps (past the end to 0, below 0 to the last) when wrap is set, else clamps to 0..count-1.
- V: on a change the cursor is stored and the GUI focus moves to that button's node (GUICore_FocusNode; no node above index 2).

## State touched

- Calls: [GUICore_FocusNode](GUICore_FocusNode.md)
- Writes: [UIGadgetFFTOMenuButtonLeft](../structs/UIGadgetFFTOMenuButtonLeft.md)

## Open questions

None recorded.
