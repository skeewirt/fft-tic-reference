# ConfirmWindow_ToggleGuideBar

- **Address:** `0x14029CEEC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_ToggleGuideBar(UIGadgetFFTOConfirmWindow *w, int showing)`
- **Callers:** ConfirmWindow_ShowHide
- **Callees:** sub_1400EB79C, UIGuide_Show

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Hides or restores the guide bar when the window shows or hides.

## Behavior

- V: state +424: 1 and showing and the guide bar is up (sub_1400EB79C) -> UIGuide_Show(.., 0) and state 2; state 2 and hiding -> UIGuide_Show(.., 1) and state 1.

## State touched

- Calls: [UIGuide_Show](UIGuide_Show.md)

## Referenced by

- Called by: [UnitDismissWindow_Show](UnitDismissWindow_Show.md)

## Open questions

None recorded.
