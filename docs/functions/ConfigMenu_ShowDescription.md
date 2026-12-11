# ConfigMenu_ShowDescription

- **Address:** `0x1401B86A8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_ShowDescription(UIAddonFFTOConfig *addon, int item)`
- **Callers:** the settings screen's cursor handler (not followed)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows a settings row's description when the cursor moves onto it.

## Behavior

- V: on a cursor change reads ConfigItem +0x3C (description_text), puts the text into the add-on's description node (+112) and plays the 'Out' and 'In' states of the node at +104.

## Notes

Name is ours. The help line at the screen's foot is a different text (ConfigMenu_SetHelpText: help_text / help_text_2).

## Open questions

None recorded.
