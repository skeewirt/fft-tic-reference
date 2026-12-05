# ConfirmWindow_ApplyCursorFlags

- **Address:** `0x14029D244`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_ApplyCursorFlags(UIGadgetFFTOConfirmWindow *w, UIDialogRow *row)`
- **Callers:** ConfirmWindow_SetDialog
- **Callees:** sub_1400F6068, ConfirmWindow_SetCursor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies the cursor-related columns of the UIDialog row to the confirm window.

## Behavior

- V: clears the option nodes (sub_1400F6068), puts the cursor on the row's default_option byte (+0x34) through ConfirmWindow_SetCursor, sets window byte +433 (mouse input) from row byte +0x3B and stops the 'Click' state on the three option nodes.

## State touched

- Calls: [ConfirmWindow_SetCursor](ConfirmWindow_SetCursor.md)

## Referenced by

- Observed behaviours: [ConfirmWindowRowColumns](../behaviors/ConfirmWindowRowColumns.md)

## Open questions

None recorded.
