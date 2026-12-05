# ConfirmWindow_SetCursor

- **Address:** `0x14029CA18`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_SetCursor(UIGadgetFFTOConfirmWindow *w, int index)`
- **Callers:** ConfirmWindow_ApplyCursorFlags, ConfirmWindow_StepCursor, ConfirmWindow_SetDialog
- **Callees:** sub_1400F5828, sub_1400F5B0C, GUICore_FocusNode

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the confirm window's cursor on an option and moves the GUI focus with it when the row allows.

## Behavior

- V: sub_1400F5828 on the option nodes; when window byte +430 (move focus with the cursor) is set, sub_1400F5B0C(focus owner = root +496, nodes, count, index) focuses the node; otherwise sub_1400F5B0C(0, ...) and GUICore_FocusNode(0) leave no focus.
- V: window +380 = index.

## State touched

- Calls: [sub_1400F5B0C](sub_1400F5B0C.md), [GUICore_FocusNode](GUICore_FocusNode.md)
- Writes: [UIGadgetFFTOConfirmWindow](../structs/UIGadgetFFTOConfirmWindow.md)

## Referenced by

- Called by: [ConfirmWindow_ApplyCursorFlags](ConfirmWindow_ApplyCursorFlags.md), [ConfirmWindow_StepCursor](ConfirmWindow_StepCursor.md)

## Open questions

None recorded.
