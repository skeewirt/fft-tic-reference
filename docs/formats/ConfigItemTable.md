# ConfigItemTable

- **Kind:** file format
- **Extension:** `.nxd`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Read by:** [ConfigMenu_ShowTab](../functions/ConfigMenu_ShowTab.md), [ConfigMenu_DrawRowValue](../functions/ConfigMenu_DrawRowValue.md), [ConfigMenu_SetHelpText](../functions/ConfigMenu_SetHelpText.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

`configitem.nxd` (nxd 250): one row per setting of the settings screens. The screen's code names which row ids it lists (0..27, 30..33, 39, 46..56); a row it does not name is never listed.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="control_kind"></a>4 | control_kind | `int32` | V | 1 a value with arrows (Select), 2 a slider, 3 an On / Off switch (Swich), 4 a value from a list (SelectList), 5 a key to press (UIDialog 232); registry ConfigItemControlKind. Checked against stock rows: 13 Horizontal Camera Inversion = 3, 7 Master Volume = 2, 0 Display Mode = 1, 46 Confirm = 5. |
| <a id="name_text"></a>56 | name_text | `int32` | V | The row's name text id. |
| <a id="description_text"></a>60 | description_text | `int32` | V | The description text id shown when the cursor moves onto the row (ConfigMenu_ShowDescription). |
| <a id="help_text_2"></a>64 | help_text_2 | `int32` | V | The foot help text id used in mode 1 (the mode select's screen). |
| <a id="help_text"></a>68 | help_text | `int32` | V | The foot help text id used in mode 0 (in game). |
| <a id="reset_group"></a>72 | reset_group | `uint8` | V | Picks the defaults pass of the row (Config_ApplyDefaultsFlaggedRows / Config_ApplyDefaultsUnflaggedRows) and, in mode 1, rows with 0 are not listed. |

## Behavior

- V: read in event 0x1E of UIAddonFFTOConfig_OnEvent, ConfigMenu_DrawRowValue and ConfigMenu_SetHelpText.

## Open questions

None recorded.
