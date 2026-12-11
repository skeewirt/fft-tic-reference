# SettingsAndUiTableColumnsNothingReads

- **Kind:** observed behaviour
- **Scope:** engine (settings, pause, add-on, key, guide, modal tables)
- **Area:** [Data access](../areas/data.md)
- **Affects:** [ConfigMenu_ShowTab](../functions/ConfigMenu_ShowTab.md), [UIAddon_ApplyRowToWidget](../functions/UIAddon_ApplyRowToWidget.md), [KeyBinding_TryAcceptKey](../functions/KeyBinding_TryAcceptKey.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Columns of the settings and UI tables that no code reads: the first dword of every row, and a few named columns.

## Behavior

- V: ConfigItem +0, +0x18, +0x1C and +0x20 are read by none of the 24 functions that fetch the table (the stock +0x18 / +0x1C hold small number pairs on the four pad rows 30..33, +0x20 the constant 76).
- V: ConfigCategory +0, ConfigPadAssign +0 and +4, ConfigPadList +0 and +0x10 (the stock +0x10 mirrors the second key of each group; the code takes that key from the option index), Pause +0 and +0x0C (a string), Resolution +0 and +0x0C, GuideCategory +0 and +4, UIAddon +0, UIAddonPriority +0, UIKeyDefine +0, +4 and +8, UIKeyboardKeyIcon +0, UIKeyboardLayout +0 and +4, UIKeyboardType +0 and +4, UIMouseCollision +0 and +4, UIPadGuide +0, +8, +0x0C, +0x10, +0x14, +0x1C, +0x20, +0x24 and +0x28 (stock text ids that are never shown), UISubMenu +0 and +4 are read by no code.
- V: the first dword of every row is never read (behaviour FirstDwordOfTableRowsIsNeverRead).

## Notes

Read by tracing every fetch of each table; the 'string' columns hold a null offset on every stock row.

## Open questions

None recorded.
