# ConfigMenu_DrawRowValue

- **Address:** `0x140190194`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_DrawRowValue(UIAddonFFTOConfig *addon, int row, int delta, int flag, int redraw)`
- **Callers:** UIAddonFFTOConfig_OnEvent, UIAddonFFTOConfig_OnInput
- **Callees:** GUISwitch_SetOn, GUISwitch_SetOff

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a row's value by item type, optionally stepping it first.

## Behavior

- V: ConfigItem column `Unknown4` is the row type: 1 a value with arrows (Select), 2 a slider, 3 an On / Off switch (Swich), 4 a value from a list (SelectList), 5 a key to press (UIDialog 232).
- V: for a switch a non-zero delta flips the value (sound 133), then the switch is set on or off through GUISwitch_SetOn / GUISwitch_SetOff.
- V: ConfigItem +4 (control_kind) is also read at 0x14019039F; for the slider rows (kind 2) the new value is current + (fast modifier ? ConfigItem +0x34 (slider_step_fast) : 1) * ConfigItem +0x30 (slider_step) * delta (0x14019081D, 0x140190845), clamped to +0x10 (slider_min) .. +0x14 (slider_max) (0x14019088B, 0x140190893).
- V: for the pad rows 30..33 it resolves ConfigItem +0x28 (config_pad_list) to a ConfigPadList row, uses its +0x0C (config_pad_assign, read at 0x1401919DA) as the first key and the option index + 1 as the second key of ConfigPadAssign and builds the icon string with ConfigMenu_BuildPadIconString.
- V: the shared value-drawing tail at 0x1401915C8 reads +8 of the Resolution table (257, fetched at 0x1401914C3) only; the option tables' +8 columns are not read there (the language names come from ConfigMenu_BuildOptionLabel).
- V: fetches ConfigCategory (249) at 0x1401902B5 / 0x1401902CB and discards the row; for UIKeyDefine it only reads the table object's entry count at +0x24 (0x140190440), not a row.

## State touched

- Calls: [GUISwitch_SetOn](GUISwitch_SetOn.md), [GUISwitch_SetOff](GUISwitch_SetOff.md)

## Referenced by

- Called by: [UIAddonFFTOConfig_OnEvent](UIAddonFFTOConfig_OnEvent.md), [UIAddonFFTOConfig_OnInput](UIAddonFFTOConfig_OnInput.md)
- Observed behaviours: [ConfigItemSlidersStepByNotchAndModifier](../behaviors/ConfigItemSlidersStepByNotchAndModifier.md)
- Reads file formats: [ConfigItemTable](../formats/ConfigItemTable.md)
- Reads tables: [NxdDataConfigCategory](../tables/NxdDataConfigCategory.md), [NxdDataConfigItem](../tables/NxdDataConfigItem.md), [NxdDataConfigItemResolution](../tables/NxdDataConfigItemResolution.md), [NxdDataConfigPadAssign](../tables/NxdDataConfigPadAssign.md), [NxdDataConfigPadList](../tables/NxdDataConfigPadList.md), [NxdDataResolution](../tables/NxdDataResolution.md)
- Resolves registries: [ConfigItemControlKind](../registries/ConfigItemControlKind.md)

## Open questions

None recorded.
