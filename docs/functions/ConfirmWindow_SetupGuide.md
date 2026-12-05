# ConfirmWindow_SetupGuide

- **Address:** `0x14029C538`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_SetupGuide(UIGadgetFFTOConfirmWindow *w)`
- **Callers:** ConfirmWindow_SetDialog (only when the row has no options)
- **Callees:** GuideEntry_Fill, sub_14029D160

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets up the guide bar of a confirm window that has no options.

## Behavior

- V: when the UIDialog row's no_button_guide byte (+0x38) is non-zero the guide node's state (+416) is 0; otherwise +416 = 1 and GuideEntry_Fill(root +496, guide node, window +200, row +0x28 or 53, row +0x2C, 1) fills the bar, then sub_14029D160 runs.

## State touched

- Calls: [GuideEntry_Fill](GuideEntry_Fill.md)

## Referenced by

- Observed behaviours: [ConfirmWindowRowColumns](../behaviors/ConfirmWindowRowColumns.md)

## Open questions

None recorded.
