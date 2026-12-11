# ConfigMenu_BuildOptionLabel

- **Address:** `0x1401B84F0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_BuildOptionLabel(UIAddonFFTOConfig *addon, int item, int value, void *out)`
- **Callers:** ConfigMenu_LayoutRow, ConfigMenu_FillRowValueText
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the label of a button-type settings row: the name of the chosen option.

## Behavior

- V: for items 4 and 5 the value is clamped to [0, option count - 1]; the option row is fetched by id = value from ConfigItemTextLanguage (260) / ConfigItemVoiceLanguage (259).
- V: the language name text id is read from that row's +8 (name_text) at 0x1401B8629, resolved through the UI text table (19) and written to the output string.
- V: the output record holds the string at +32, the index at +40 and the option count at +44.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [ConfigMenu_FillRowValueText](ConfigMenu_FillRowValueText.md)
- Observed behaviours: [SettingsOptionTablesValueAndLabelColumns](../behaviors/SettingsOptionTablesValueAndLabelColumns.md)

## Notes

Name is ours. This is the only reader of the language tables' +8 column (name_text). The other option tables' +8 columns are never read.

## Open questions

None recorded.
