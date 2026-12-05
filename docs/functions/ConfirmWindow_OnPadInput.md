# ConfirmWindow_OnPadInput

- **Address:** `0x14029CCA0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_OnPadInput(UIGadgetFFTOConfirmWindow *w, ...)`
- **Callers:** vtable 0x140717D58 slot 8
- **Callees:** sub_1402AB47C, UIMenuFunction_OnInput, ConfirmWindow_OnInputNoOptions, SeDefine_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Pad input of the confirm window (slot 8 of the first vtable).

## Behavior

- V: with options: confirm (action 26) or the auto-confirm flag (+434) sets the answer to the cursor index and plays the sound +400 + 4 x cursor; back (sub_1402AB47C: action 27, which also calls the menu interface's back-sound slot) sets the answer to count - 1 when +429 is set, else 100; any other input goes to UIMenuFunction_OnInput and a changed cursor plays the sound +416.
- V: without options the input goes to ConfirmWindow_OnInputNoOptions.

## State touched

- Calls: [UIMenuFunction_OnInput](UIMenuFunction_OnInput.md), [ConfirmWindow_OnInputNoOptions](ConfirmWindow_OnInputNoOptions.md)
- Reads: [UIGadgetFFTOConfirmWindow](../structs/UIGadgetFFTOConfirmWindow.md)

## Referenced by

- Observed behaviours: [ConfirmWindowRowColumns](../behaviors/ConfirmWindowRowColumns.md)

## Open questions

None recorded.
