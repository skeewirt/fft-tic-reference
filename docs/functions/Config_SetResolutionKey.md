# Config_SetResolutionKey

- **Address:** `0x1400B6050`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Config_SetResolutionKey(uint8_t *config, int resolutionKey)`
- **Callers:** Config_StoreSettingValue, the settings screen
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores a Resolution key into the config block and copies the row's width and height.

## Behavior

- V: fetches the Resolution row (table 257, cache qword_143CD9EB0) of the key; config +248 = row +4 (width), +252 = row +8 (height).
- V: stores the key as config byte +16, sets bit 1 of the dword at +220 and, when the key differs from the old one, byte +225 (changed).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Writes: [g_ConfigData](../globals/g_ConfigData.md)

## Referenced by

- Called by: [Config_StoreSettingValue](Config_StoreSettingValue.md)

## Notes

Name is ours. Reads Resolution +4 and +8 (width, height); +0 and the +0x0C string are never read.

## Open questions

None recorded.
