# SettingsScreenModeSelectsRowsAndHelp

- **Kind:** observed behaviour
- **Scope:** engine (settings screen, add-on byte +52)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [ConfigMenu_ShowTab](../functions/ConfigMenu_ShowTab.md), [ConfigMenu_SetHelpText](../functions/ConfigMenu_SetHelpText.md), [ConfigMenu_SetTabTitles](../functions/ConfigMenu_SetTabTitles.md), [UIAgentFFTOSystem_OpenConfig](../functions/UIAgentFFTOSystem_OpenConfig.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The settings screen has two modes set by its opener: in mode 1 (opened from the boot sequence) a row with reset_group 0 is hidden and the second help column is used; in mode 0 (the in-game menu path) every row of the tab is listed.

## Behavior

- V: UIAgentFFTOSystem_OpenConfig stores its argument in the new add-on's byte +52 (mode) right after the constructor; Boot_Update passes 1, the in-game path 0.
- V: ConfigMenu_ShowTab hides a row whose ConfigItem +0x48 (reset_group) is 0 while the mode is non-zero (the test at 0x14018EC12).
- V: ConfigMenu_SetHelpText uses ConfigItem +0x40 (help_text_2) in mode 1 and +0x44 (help_text) in mode 0 (0x140192BC1 / 0x140192BEA).
- V: ConfigMenu_SetTabTitles picks the header text 2209 or 2613 by the mode.

## Notes

The byte is the field `mode` of UIAddonFFTOConfig.

## Open questions

None recorded.
