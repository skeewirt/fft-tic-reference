# ConfirmWindowRowColumns

- **Kind:** observed behaviour
- **Scope:** engine (UIDialog table 34)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [ConfirmWindow_SetDialog](../functions/ConfirmWindow_SetDialog.md), [ConfirmWindow_ApplyCursorFlags](../functions/ConfirmWindow_ApplyCursorFlags.md), [ConfirmWindow_SetupGuide](../functions/ConfirmWindow_SetupGuide.md), [ConfirmWindow_OnPadInput](../functions/ConfirmWindow_OnPadInput.md), [UIGadgetFFTOConfirmWindow](../structs/UIGadgetFFTOConfirmWindow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What the columns of a UIDialog row do in the confirm window: message and option texts, sounds, the default option, and the guide bar and input flags.

## Behavior

- V: the message text is +0x4; the option texts are +0x8, +0xC, +0x10; the option count is the number of those that are non-zero.
- V: se_define (+0x14) is the cursor sound; se_define_2 (+0x18) the back sound; se_define_3..5 (+0x1C..+0x24) the confirm sounds of the three options; se_define_6 (+0x30) the close sound. Every stock value is a SeDefine key.
- V: ui_button_guide (+0x28, default 53 when 0) and ui_button_guide_2 (+0x2C) are the guide bar entries of a window with no options; no_button_guide (+0x38) non-zero leaves the bar out.
- V: default_option (+0x34) is the option the cursor starts on; byte +0x35 makes back answer the last option; +0x36 moves the GUI focus with the cursor; +0x37 non-zero starts the guide bar state at 1; +0x39 draws the dark backdrop; +0x3A switches the close sound on; +0x3B enables the mouse.
- V: the column at +0x0 is not read.

## Open questions

None recorded.
