# ConfirmWindow_OnInputTest

- **Address:** `0x14029CB30`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_OnInputTest(UIGadgetFFTOConfirmWindow *w, ...)`
- **Callers:** vtable 0x140717D58 slot 7
- **Callees:** sub_140152494, SeDefine_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The same decisions as ConfirmWindow_OnPadInput, taken through Input_TestAction (slot 7 of the first vtable).

## Behavior

- V: on back it calls slot 1 of the menu interface (the back sound) itself.
- V: an option whose per-option dword (+388 + 4 x i) is above 0 calls sub_140152494 instead of answering.

## Open questions

None recorded.
