# Config_ResolveSettingValue

- **Address:** `0x1400B6B10`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int Config_ResolveSettingValue(void *a1, int item, const int *idAndValue)`
- **Callers:** Config_ApplyItemDefault, Config_InitDefaultResolution
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, Input_RemapButtonForKeyboardType

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resolves a (setting id, value) pair read from a ConfigItem row (+8 id, +0x0C default) to the engine's value for that setting.

## Behavior

- V: the pair is read from the row address +8: the 16-bit setting id at +0 (0x1400B6B65), the dword at +4 is the stored default key.
- V: ids 0x137 (311) / 0x139 (313) / 0x140 (320) / 0x149 (329) / 0x14B (331) (reached by a subtract-and-test chain starting at 0x137, so only 0x137 appears as an immediate) look the key up as a row id of ConfigItemScreenMode (251), ConfigItemResolution (252), the table 265, ConfigItemCursorMoveType (268) and ConfigItemEnableDOF (271) and return the row's value (+4); id 47 maps through sub_1400F20C0 (Input_RemapButtonForKeyboardType); any other id returns the value unchanged.
- V: with the item argument 39 and a valid renderer it returns 2 when the renderer state is 1 or 2.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [Input_RemapButtonForKeyboardType](Input_RemapButtonForKeyboardType.md)

## Referenced by

- Appears in flows: [SettingsDefaultsApplication](../flows/SettingsDefaultsApplication.md)
- Called by: [Config_ApplyItemDefault](Config_ApplyItemDefault.md), [Config_InitDefaultResolution](Config_InitDefaultResolution.md)
- Observed behaviours: [SettingsOptionTablesValueAndLabelColumns](../behaviors/SettingsOptionTablesValueAndLabelColumns.md)
- Resolves registries: [ConfigSettingIdResolution](../registries/ConfigSettingIdResolution.md)

## Notes

Name is ours. This is why ConfigItem +8 (setting_id) is a 16-bit id and +0x0C (default_option) a key into the option table of that setting.

## Open questions

None recorded.
