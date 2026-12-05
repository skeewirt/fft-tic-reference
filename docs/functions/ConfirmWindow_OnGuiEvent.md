# ConfirmWindow_OnGuiEvent

- **Address:** `0x14029D024`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_OnGuiEvent(UIGadgetFFTOConfirmWindow *w, GUIEvent *ev)`
- **Callers:** vtable 0x140717D58 slot 2
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Mouse events of the confirm window (slot 2 of the first vtable).

## Behavior

- V: only when +433 (mouse input) is set: event 12 (hover) on an option node (kind 5, index at node +548) sets the pending cursor +384 to that index; 13 sets it to -1; 16 (click) sets +384 to the index, +435 = 1 and stops a state on the node.

## State touched

- Writes: [UIGadgetFFTOConfirmWindow](../structs/UIGadgetFFTOConfirmWindow.md)

## Open questions

None recorded.
