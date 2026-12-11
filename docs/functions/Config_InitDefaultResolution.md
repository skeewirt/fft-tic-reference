# Config_InitDefaultResolution

- **Address:** `0x1400B6120`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Config_InitDefaultResolution(uint8_t *config, int width, int height)`
- **Callers:** not followed
- **Callees:** Config_ResolveSettingValue, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the initial resolution: stores width and height and, when either is 0, replaces both by the default Resolution row.

## Behavior

- V: stores the given width and height; when either is 0 it fetches ConfigItem row 1 and passes its setting id and default (+8 = 313, +0x0C) through Config_ResolveSettingValue (call at 0x1400B61E3) to get the default Resolution key.
- V: looks that key up in Resolution (257) and copies its +4 and +8 into the config block's +248 and +252.

## State touched

- Calls: [Config_ResolveSettingValue](Config_ResolveSettingValue.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Writes: [g_ConfigData](../globals/g_ConfigData.md)

## Notes

Name is ours.

## Open questions

None recorded.
