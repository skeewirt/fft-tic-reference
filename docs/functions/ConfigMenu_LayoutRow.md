# ConfigMenu_LayoutRow

- **Address:** `0x1401B7600`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_LayoutRow(UIAddonFFTOConfig *addon, int row)`
- **Callers:** the row list's draw path (not followed)
- **Callees:** sub_1401B7E78, sub_1401B7CAC, sub_1401B7BA8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lays out one settings row of the row list by the row's control kind.

## Behavior

- V: fetches the row's list entry from the add-on's list of 12-byte entries (+0 item id, +4 value, +8 enabled byte).
- V: switches on ConfigItem +4 (control_kind): 1 and 4 call the button layout routine (sub_1401B7E78), which gets its text from ConfigMenu_BuildOptionLabel; 2 calls the slider layout routine (sub_1401B7CAC) with the value, ConfigItem +0x10 (slider_min) and +0x14 (slider_max); 3 calls the switch routine (sub_1401B7BA8); 5 takes the slider path's call too (the shared call).
- V: reads the row's name text id from ConfigItem +0x38 (name_text) and disables the row's components when the list entry's enabled byte is 0.

## Referenced by

- Observed behaviours: [ConfigItemSlidersStepByNotchAndModifier](../behaviors/ConfigItemSlidersStepByNotchAndModifier.md)
- Resolves registries: [ConfigItemControlKind](../registries/ConfigItemControlKind.md)

## Notes

Name is ours. The slider bounds are the ConfigItem columns slider_min / slider_max.

## Open questions

None recorded.
