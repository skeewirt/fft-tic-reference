# ConfigMenu_OnRowValueChanged

- **Address:** `0x1401922F4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_OnRowValueChanged(UIAddonFFTOConfig *addon, int item, int value)`
- **Callers:** UIAddonFFTOConfig_OnEvent
- **Callees:** Config_StoreSettingValue, ConfigMenu_UpdateFooter, ConfigMenu_SetHelpText

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies a changed settings value: records old and new, writes the setting, marks the screen as changed and refreshes the guide bar and help text.

## Behavior

- V: stores the old and new values (add-on +892 and +648); when item 1 (resolution) changed it updates the resolution dwords, otherwise calls Config_StoreSettingValue.
- V: when the row's ConfigItem +0x48 (reset_group) is non-zero (0x1401924BF) it sets addon +53 and +54 (+54 = whether ConfigItem +4 (control_kind) is 2); +4 is read at 0x1401924E3.
- V: then redraws the guide buttons (ConfigMenu_UpdateFooter) and the help text (ConfigMenu_SetHelpText).

## State touched

- Calls: [Config_StoreSettingValue](Config_StoreSettingValue.md), [ConfigMenu_UpdateFooter](ConfigMenu_UpdateFooter.md), [ConfigMenu_SetHelpText](ConfigMenu_SetHelpText.md)

## Notes

Name is ours.

## Open questions

None recorded.
