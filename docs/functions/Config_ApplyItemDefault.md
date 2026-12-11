# Config_ApplyItemDefault

- **Address:** `0x1400B6498`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Config_ApplyItemDefault(int item)`
- **Callers:** Config_ApplyDefaultsFlaggedRows, Config_ApplyDefaultsUnflaggedRows
- **Callees:** Config_ResolveSettingValue, Config_StoreSettingValue, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies one settings row's default to the config block.

## Behavior

- V: fetches ConfigItem row 'item'; skips items 4, 5 and 27; passes the setting id and default (row +8 as the address, 0x1400B6527) to Config_ResolveSettingValue, then the result to Config_StoreSettingValue.

## State touched

- Calls: [Config_ResolveSettingValue](Config_ResolveSettingValue.md), [Config_StoreSettingValue](Config_StoreSettingValue.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Appears in flows: [SettingsDefaultsApplication](../flows/SettingsDefaultsApplication.md)
- Called by: [Config_ApplyDefaultsFlaggedRows](Config_ApplyDefaultsFlaggedRows.md), [Config_ApplyDefaultsUnflaggedRows](Config_ApplyDefaultsUnflaggedRows.md)

## Notes

Name is ours. The default of items 4 and 5 (languages) is never applied here.

## Open questions

None recorded.
