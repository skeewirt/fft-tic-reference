# ConfirmWindow_StepCursor

- **Address:** `0x14029D0E8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_StepCursor(UIGadgetFFTOConfirmWindow *w, int step, int wrap)`
- **Callers:** menu interface slot 3
- **Callees:** ConfirmWindow_SetCursor, SeDefine_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Slot 3 of the confirm window's menu interface: moves the cursor by a step.

## Behavior

- V: cursor + step with wrap (a3) or clamp, then the cursor sound +416.

## State touched

- Calls: [ConfirmWindow_SetCursor](ConfirmWindow_SetCursor.md)

## Open questions

None recorded.
