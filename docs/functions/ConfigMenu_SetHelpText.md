# ConfigMenu_SetHelpText

- **Address:** `0x1401928AC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_SetHelpText(UIAddonFFTOConfig *addon, int item)`
- **Callers:** UIAddonFFTOConfig_OnEvent
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the help line (the Text part of Config/TextArea) from the item's help text id.

## Behavior

- V: `GUITextNode_SetTextExpandedTemp`, then text id 0; the id is ConfigItem +64 in mode 1 and +68 in mode 0; called on event 0x20.
- V: item 17 uses the option table 265 row (key = addon +472) +0x0C as the help text; item 16 uses the ConfigItemCursorMoveType row (key = addon +468) +0x0C (help_text) when g_InputModule +13696 is not 1, else +0x10 (help_text_2) (0x140192B10, 0x140192AEF); every other item uses ConfigItem +0x40 (help_text_2) when the add-on's mode byte +52 is non-zero, else +0x44 (help_text) (0x140192BC1 / 0x140192BEA).

## Referenced by

- Called by: [ConfigMenu_OnRowValueChanged](ConfigMenu_OnRowValueChanged.md), [UIAddonFFTOConfig_OnEvent](UIAddonFFTOConfig_OnEvent.md)
- Observed behaviours: [SettingsOptionTablesValueAndLabelColumns](../behaviors/SettingsOptionTablesValueAndLabelColumns.md), [SettingsScreenModeSelectsRowsAndHelp](../behaviors/SettingsScreenModeSelectsRowsAndHelp.md)
- Reads file formats: [ConfigItemTable](../formats/ConfigItemTable.md)
- Reads tables: [NxdDataConfigItem](../tables/NxdDataConfigItem.md), [NxdDataConfigItemCursorMoveType](../tables/NxdDataConfigItemCursorMoveType.md), [NxdDataUI](../tables/NxdDataUI.md)

## Open questions

None recorded.
