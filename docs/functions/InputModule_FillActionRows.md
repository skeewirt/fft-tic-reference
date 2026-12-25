# InputModule_FillActionRows

- **Address:** `0x1400F17D4`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `void InputModule_FillActionRows(int64_t module, int64_t a2)`
- **Callers:** Input_ListenerBroadcast
- **Callees:** sub_1400F1D2C, InputModule_RefreshKeyboardLayout, sub_1400EFB50, memset

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the input module's action rows for the frame from the state of the devices.

## Behavior

- V: does nothing until byte +13,727 of the module is set.
- V: a set byte +13,729 clears the pressed and held bytes of all 256 rows once.
- V: the float at +13,708 is a time during which the input is paused.

## State touched

- Calls: [InputModule_RefreshKeyboardLayout](InputModule_RefreshKeyboardLayout.md)

## Open questions

None recorded.
