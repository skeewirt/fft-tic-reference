# Config_ApplyDefaultsFlaggedRows

- **Address:** `0x1400B6288`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Config_ApplyDefaultsFlaggedRows(void)`
- **Callers:** sub_1400B5E00 (calls both passes in this order)
- **Callees:** Config_ApplyItemDefault

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Defaults pass 1: applies the default of every ConfigItem row whose reset_group byte (+0x48) is non-zero.

## Behavior

- V: walks every ConfigItem entry and calls Config_ApplyItemDefault for the rows with +0x48 != 0 (the test at 0x1400B633D).

## State touched

- Calls: [Config_ApplyItemDefault](Config_ApplyItemDefault.md)

## Referenced by

- Appears in flows: [SettingsDefaultsApplication](../flows/SettingsDefaultsApplication.md)

## Notes

Name is ours. 43 stock rows have the byte set, 18 have it clear (counted over the rows).

## Open questions

None recorded.
