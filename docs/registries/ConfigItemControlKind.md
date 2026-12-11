# ConfigItemControlKind

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [ConfigMenu_LayoutRow](../functions/ConfigMenu_LayoutRow.md), [ConfigMenu_FillRowValueText](../functions/ConfigMenu_FillRowValueText.md), [ConfigMenu_DrawRowValue](../functions/ConfigMenu_DrawRowValue.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The values of ConfigItem control_kind (+4): the kind of control a settings row draws.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="select"></a>1 | `select` | `arrows` | V | A value with arrows (the Select parts), text from the option table (ConfigMenu_BuildOptionLabel). |
| <a id="slider"></a>2 | `slider` | `slider` | V | A slider between ConfigItem slider_min (+0x10) and slider_max (+0x14), stepped by slider_step (+0x30) or slider_step_fast (+0x34). |
| <a id="switch"></a>3 | `switch` | `on / off` | V | An on / off switch (state id 2311 or 2310 for the text). |
| <a id="select_list"></a>4 | `select_list` | `list` | V | A value chosen from a list (SelectList); laid out like kind 1. |
| <a id="key_prompt"></a>5 | `key_prompt` | `dialog 232` | V | A key to press (UIDialog 232). |

## Behavior

- V: read at 0x140193AB0 (ConfigMenu_EnableRowWidgets: 1 = arrow pair, 2 = slider, 3 = switch) and at 0x14019039F (ConfigMenu_DrawRowValue).

## Open questions

None recorded.
