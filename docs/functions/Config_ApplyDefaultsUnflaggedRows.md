# Config_ApplyDefaultsUnflaggedRows

- **Address:** `0x1400B6390`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Config_ApplyDefaultsUnflaggedRows(void)`
- **Callers:** sub_1400B5E00 (after pass 1)
- **Callees:** Config_ApplyItemDefault

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Defaults pass 2: applies the default of every ConfigItem row whose reset_group byte (+0x48) is 0.

## Behavior

- V: walks every ConfigItem entry and calls Config_ApplyItemDefault for the rows with +0x48 == 0.

## State touched

- Calls: [Config_ApplyItemDefault](Config_ApplyItemDefault.md)

## Referenced by

- Appears in flows: [SettingsDefaultsApplication](../flows/SettingsDefaultsApplication.md)

## Notes

Name is ours. The two passes differ only in the byte test, so the byte decides the order in which the defaults are applied, not whether.

## Open questions

None recorded.
