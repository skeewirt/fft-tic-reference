# ConfigSettingIdResolution

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [Config_ResolveSettingValue](../functions/Config_ResolveSettingValue.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The ConfigItem setting ids (+8, a 16-bit id) that Config_ResolveSettingValue resolves through an option table; the paired +0x0C default is a row id of that table.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="input_remap"></a>47 | `input_remap` | `Input_RemapButtonForKeyboardType` | V | The value is remapped through the UIKeyboardType rows. |
| <a id="screen_mode"></a>311 | `screen_mode` | `ConfigItemScreenMode (251)` | V | The row's value (+4) of the chosen option. |
| <a id="resolution"></a>313 | `resolution` | `ConfigItemResolution (252)` | V | Resolution key of the chosen row. |
| <a id="option_265"></a>320 | `option_265` | `option table 265` | V | The value (+4) of the option table with id 265 (the setting of row 17). |
| <a id="cursor_move_type"></a>329 | `cursor_move_type` | `ConfigItemCursorMoveType (268)` | V | The row's value (+4). |
| <a id="enable_dof"></a>331 | `enable_dof` | `ConfigItemEnableDOF (271)` | V | The row's value (+4). |

## Behavior

- V: any other setting id is returned unchanged.

## Notes

A row of the option table is found by its id, not by its position.

## Open questions

None recorded.
