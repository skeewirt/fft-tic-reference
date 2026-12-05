# KeyBindingDwordLayout

- **Kind:** observed behaviour
- **Scope:** engine (input rows, UIKeyAssign, UIKeyConfig)
- **Area:** [Input](../areas/input.md)
- **Affects:** [InputRows_ApplyKeyBindings](../functions/InputRows_ApplyKeyBindings.md), [InputRows_ApplyKeyConfig](../functions/InputRows_ApplyKeyConfig.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a key binding dword of the input rows is laid out, and how the saved key configuration replaces default keys.

## Behavior

- V: low 16 bits = the key code; 0x10000 = ctrl, 0x20000 = alt, 0x40000 = shift, 0x80000 = long press (UIKeyAssign bytes +0x24 / +0x28, +0x25 / +0x29, +0x23 / +0x27, +0x26 / +0x2C for the first and second binding); 0x100000 comes from byte +0x2D and no code tests it (the bindings' only reader in play, Input_UpdateActionRow, tests bits 16..19).
- V: bindings live at input rows +1376 + 48 x action (+16 for the second); the pad binding at +1360.
- V: InputRows_ApplyKeyConfig walks rows 1..11 of UIKeyConfig; for each, the default key of its first action is replaced in both bindings of every listed action by the configured key, keeping the modifier flags.

## Open questions

None recorded.
