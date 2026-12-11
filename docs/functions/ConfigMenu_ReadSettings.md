# ConfigMenu_ReadSettings

- **Address:** `0x14018C72C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_ReadSettings(UIAddonFFTOConfig *addon)`
- **Callers:** UIAddonFFTOConfig_Update
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads the game settings' values per ConfigItem id into +648 of the add-on, every frame.

## Behavior

- I: the add-on compares the copy with the shown values (+404) to redraw rows changed elsewhere.
- V: for each item it walks the option table by index comparing the row's +4 (value) with the live value (a byte or dword of g_ConfigData); when found it stores the index at addon +4 * item + 404 and the value at +4 * item + 648; when not found it takes the default option key from ConfigItem +0x0C (default_option), looks that row up by id and stores its +4.
- V: the option-table value compares are at 0x14018C817 (ConfigItemScreenMode, 251), 0x14018CD87 (ConfigItemEnableDOF, 271), 0x14018CF7A (ConfigItemTextLanguage, 260), 0x14018D366 (ConfigItemVoiceLanguage, 259), 0x14018D645 (ConfigItemCursorMoveType, 268), 0x14018DA58 (ConfigItemForwardEnabledType, 323) and 0x14018DC8C (ConfigItemButtonType, 288).
- V: items covered directly: 0, 1, 3, 4, 5, 16, 17, 22, 27, 39 and 46..52 (the volume rows through ConfigItem +0x2C, setting_index). The resolution item has an extra branch that refreshes g_ConfigData +248..260 from the add-on's resolution list at +3312.

## Referenced by

- Called by: [UIAddonFFTOConfig_Update](UIAddonFFTOConfig_Update.md)
- Observed behaviours: [SettingsOptionTablesValueAndLabelColumns](../behaviors/SettingsOptionTablesValueAndLabelColumns.md)
- Reads tables: [NxdDataConfigItem](../tables/NxdDataConfigItem.md), [NxdDataConfigItemButtonType](../tables/NxdDataConfigItemButtonType.md), [NxdDataConfigItemCursorMoveType](../tables/NxdDataConfigItemCursorMoveType.md), [NxdDataConfigItemForwardEnabledType](../tables/NxdDataConfigItemForwardEnabledType.md), [NxdDataConfigItemResolution](../tables/NxdDataConfigItemResolution.md), [NxdDataConfigItemTextLanguage](../tables/NxdDataConfigItemTextLanguage.md), [NxdDataConfigItemVoiceLanguage](../tables/NxdDataConfigItemVoiceLanguage.md)

## Open questions

None recorded.
