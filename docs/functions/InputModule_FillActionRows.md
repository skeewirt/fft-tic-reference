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
- V: it runs once a frame, from Input_ListenerBroadcast, before the UI core gets the devices' state and before any screen reads a button; that function copies the module's own state (+8, 1,352 bytes) back over the devices' afterwards, so what is cleared in the module is gone for the readers of the raw pad too (the battle's tile cursor reads its sticks from there).
- V: while the pause time runs it empties the rows (Input_ClearActionRows) and the mouse, key and pad state, in the module and in `a2`; a pause for one action only empties that action's row.
- V: byte +13,731 set does the same in every frame until it is cleared (sub_1401B29F0 and sub_1401B321C set it, five functions beside them clear it).

## State touched

- Calls: [InputModule_RefreshKeyboardLayout](InputModule_RefreshKeyboardLayout.md)

## Open questions

None recorded.
