# InputRows_ApplyKeyConfig

- **Address:** `0x1400F2130`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void InputRows_ApplyKeyConfig(void)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies the player's saved key configuration to the key bindings of the input rows.

## Behavior

- V: for rows 1..11 of UIKeyConfig (table 331): the default key of the row's first action (UIKeyAssign +0x10) is replaced, in both key bindings of every listed action, by the configured key g_ConfigData +128 + 4 x i; the modifier flags are kept.

## Referenced by

- Observed behaviours: [KeyBindingDwordLayout](../behaviors/KeyBindingDwordLayout.md)

## Notes

Binding dword layout (V, InputRows_ApplyKeyBindings): low 16 bits key code, 0x10000 ctrl (+0x24 / +0x28), 0x20000 alt (+0x25 / +0x29), 0x40000 shift (+0x23 / +0x27), 0x80000 long press (+0x26 / +0x2C), 0x100000 = +0x2D (no reader found). Bindings sit at input rows +1376 + 48 x action (+16 for the second); the pad binding at +1360.

## Open questions

None recorded.
