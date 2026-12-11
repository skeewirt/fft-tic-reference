# Config_StoreSettingValue

- **Address:** `0x1400B6544`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Config_StoreSettingValue(int item, int value)`
- **Callers:** Config_ApplyItemDefault, ConfigMenu_OnRowValueChanged
- **Callees:** Config_SetResolutionKey, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes a settings value into the config block (g_ConfigData) by item id.

## Behavior

- V: a long switch on the item id stores the value into the block: 0 -> byte +17 (and +220 |= 2); 1 -> Config_SetResolutionKey; 2 -> byte +19; 3 -> byte +18; 4.. -> the low 5 bits of byte +21; 11 -> dword +40; 12..15 -> bytes +44..+50; 16 -> byte +51; 17 -> byte +196; 18 -> byte +53 (and a bit in dword_140782A24); 19 -> byte +52; 21 -> byte +54; 22 -> byte +55; 23 -> byte +57; 24 -> byte +59; 25 -> byte +61; 26 -> byte +60; 27 -> bits 5 and 6 of byte +21; 30 and 31 -> the buttons of the ConfigPadList row (+4); 39 -> dword +128; 46 and 48..55 -> dword at +128 + 4 * (ConfigItem +0x2C, setting_index).
- V: every branch also sets the changed byte at +225.
- V: the volume rows (46..56) use the 46 case, so ConfigItem +0x2C picks the dword slot.

## State touched

- Calls: [Config_SetResolutionKey](Config_SetResolutionKey.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Writes: [g_ConfigData](../globals/g_ConfigData.md)

## Referenced by

- Appears in flows: [SettingsDefaultsApplication](../flows/SettingsDefaultsApplication.md)
- Called by: [ConfigMenu_OnRowValueChanged](ConfigMenu_OnRowValueChanged.md), [Config_ApplyItemDefault](Config_ApplyItemDefault.md)

## Notes

Name is ours. The branch list was read in the order the notes give; the byte offsets are of the config block g_ConfigData points at.

## Open questions

? the item-to-setting meaning of each branch (the screen's row labels were not matched).
