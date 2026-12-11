# ConfigMenu_FillRowValueText

- **Address:** `0x1401B7884`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_FillRowValueText(UIAddonFFTOConfig *addon, int row)`
- **Callers:** the row list's draw path (not followed)
- **Callees:** ConfigMenu_BuildOptionLabel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the value text of a settings row (the 'TextSet' part) by the row's control kind.

## Behavior

- V: reads ConfigItem +0x38 (name_text) and switches on ConfigItem +4: 1 and 4 build the key or button label with ConfigMenu_BuildOptionLabel into a text buffer; 2 prints the current value as a decimal number; 3 sets the switch state id 2311 (or 2310 when the value is 0).
- V: disables the row's component first.

## State touched

- Calls: [ConfigMenu_BuildOptionLabel](ConfigMenu_BuildOptionLabel.md)

## Referenced by

- Resolves registries: [ConfigItemControlKind](../registries/ConfigItemControlKind.md)

## Notes

Name is ours.

## Open questions

None recorded.
