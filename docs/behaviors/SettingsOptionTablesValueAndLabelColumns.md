# SettingsOptionTablesValueAndLabelColumns

- **Kind:** observed behaviour
- **Scope:** engine (ConfigItem option tables 251, 252, 259, 260, 268, 271, 288, 323)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [ConfigMenu_ReadSettings](../functions/ConfigMenu_ReadSettings.md), [ConfigMenu_BuildOptionLabel](../functions/ConfigMenu_BuildOptionLabel.md), [ConfigMenu_SetHelpText](../functions/ConfigMenu_SetHelpText.md), [Config_ResolveSettingValue](../functions/Config_ResolveSettingValue.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every option table of the settings screen has a value column (+4) that the screen compares with the live setting; the other columns are mostly unread: only the language tables' names (+8) and the cursor-move table's two help texts are read.

## Behavior

- V: the value (+4) is compared with the live setting in ConfigMenu_ReadSettings at 0x14018C817 (ScreenMode, 251), 0x14018CD87 (EnableDOF, 271), 0x14018CF7A (TextLanguage, 260), 0x14018D366 (VoiceLanguage, 259), 0x14018D645 (CursorMoveType, 268), 0x14018DA58 (ForwardEnabledType, 323) and 0x14018DC8C (ButtonType, 288); Config_ResolveSettingValue also reads it for the default.
- V: +8 of ConfigItemTextLanguage and ConfigItemVoiceLanguage is the language's name text id, read at 0x1401B8629 (ConfigMenu_BuildOptionLabel); +8 of ConfigItemScreenMode, ButtonType, CursorMoveType and EnableDOF is read by no code. The shared tail of ConfigMenu_DrawRowValue at 0x1401915C8 reads +8 of the Resolution table (257) only.
- V: ConfigItemCursorMoveType +0x0C (help_text) and +0x10 (help_text_2) are read by ConfigMenu_SetHelpText (0x140192B10 / 0x140192AEF) by the input module's mode byte.
- V: every row's +0 is 0 and is never read; a row is found by its id, not by its place.

## Open questions

None recorded.
