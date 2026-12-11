# ConfigItemSlidersStepByNotchAndModifier

- **Kind:** observed behaviour
- **Scope:** engine (ConfigItem slider columns)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [ConfigMenu_DrawRowValue](../functions/ConfigMenu_DrawRowValue.md), [ConfigMenu_LayoutRow](../functions/ConfigMenu_LayoutRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A settings slider moves by slider_step (+0x30) per input notch, or by slider_step_fast (+0x34) times that step while the fast modifier is held, clamped to slider_min (+0x10) .. slider_max (+0x14).

## Behavior

- V: the new value is current + multiplier * slider_step * delta, with the multiplier slider_step_fast when the modifier is held and 1 otherwise (0x14019081D, 0x140190845), clamped at 0x14019088B / 0x14019088F; ConfigMenu_LayoutRow passes the same bounds when it lays the slider out (0x1401B785A, 0x1401B7870).
- V: ConfigItem +0x2C (setting_index) is the slot (1..11) of the settings dword array at g_ConfigData +128 that the volume rows write; the value is read at 0x14018DE52.

## Open questions

None recorded.
