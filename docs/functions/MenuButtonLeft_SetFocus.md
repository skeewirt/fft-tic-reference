# MenuButtonLeft_SetFocus

- **Address:** `0x1402ABDF4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MenuButtonLeft_SetFocus(UIGadgetFFTOMenuButtonLeft *g, bool release)`
- **Callers:** sub_140198A90, sub_1401B07EC
- **Callees:** GUICore_IsFocusTarget, GUICore_FocusNode, GUINode_StopState, GUINode_PlayStateAtFrame

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the GUI focus to the button under the cursor, or takes it away, and shows the cursor-over look on that button.

## Behavior

- V: needs the column node (+320) and a cursor of 0..2; the focus owner is the column node's +496.
- V: release set and the button holds the focus: GUICore_FocusNode(0) and the 'CursorOut' state (g_UINameTable +4712) stops on the button.
- V: release clear and the button does not hold the focus: GUICore_FocusNode(button).
- V: in every case the 'CursorOver' state (g_UINameTable +4696) is played on the button at frame -1.

## State touched

- Calls: [GUICore_IsFocusTarget](GUICore_IsFocusTarget.md), [GUICore_FocusNode](GUICore_FocusNode.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md)
- Reads: [UIGadgetFFTOMenuButtonLeft](../structs/UIGadgetFFTOMenuButtonLeft.md)

## Referenced by

- Called by: [PoachersDen_TopOnState](PoachersDen_TopOnState.md)

## Open questions

? what frame -1 means for GUINode_PlayStateAtFrame here (I: the state's last frame, so the highlight stays on).
