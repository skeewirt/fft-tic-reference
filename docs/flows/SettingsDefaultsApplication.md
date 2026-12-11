# SettingsDefaultsApplication

- **Kind:** flow
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the settings' default values reach the config block: two passes over the ConfigItem rows, each resolving the row's (setting id, default) pair through its option table.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1"></a>1 | [Config_ApplyDefaultsFlaggedRows](../functions/Config_ApplyDefaultsFlaggedRows.md) | V | Pass 1: every row whose reset_group (+0x48) is non-zero. |
| <a id="2"></a>2 | [Config_ApplyDefaultsUnflaggedRows](../functions/Config_ApplyDefaultsUnflaggedRows.md) | V | Pass 2: every row whose reset_group is 0. |
| <a id="3"></a>3 | [Config_ApplyItemDefault](../functions/Config_ApplyItemDefault.md) | V | Per row: items 4, 5 and 27 are skipped; the row's +8 / +0x0C pair is resolved. |
| <a id="4"></a>4 | [Config_ResolveSettingValue](../functions/Config_ResolveSettingValue.md) | V | The default option key becomes the setting's value through the option table of that setting id (registry ConfigSettingIdResolution). |
| <a id="5"></a>5 | [Config_StoreSettingValue](../functions/Config_StoreSettingValue.md) | V | The value is written into the config block (g_ConfigData) and the changed byte is set. |

## Behavior

- V: sub_1400B5E00 calls both passes in this order.

## Notes

The two passes differ only in the byte test, so reset_group orders the work; it does not exclude rows.

## Open questions

None recorded.
