# ConfirmWindow_OnInputNoOptions

- **Address:** `0x14029CDC0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_OnInputNoOptions(UIGadgetFFTOConfirmWindow *w, ...)`
- **Callers:** ConfirmWindow_OnPadInput
- **Callees:** SeDefine_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Input of a confirm window with no options: any of the close actions closes it.

## Behavior

- V: actions 26, 21 and 27 (and 22 when the mouse flag +433 is set) close it: when +432 is set the close sound (+420, default 101) plays; the answer is 105.

## Referenced by

- Called by: [ConfirmWindow_OnPadInput](ConfirmWindow_OnPadInput.md)

## Open questions

None recorded.
