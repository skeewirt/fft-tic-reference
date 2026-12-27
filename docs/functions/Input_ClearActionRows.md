# Input_ClearActionRows

- **Address:** `0x1400F10EC`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `void Input_ClearActionRows(void *state)`
- **Callers:** InputModule_FillActionRows, Input_PauseFor, TavernTop_OnInput, ConfirmWindow_OnInput, sub_14011A68C, sub_1401AAAF0, sub_1401AC284, sub_1401AE470, sub_1401C410C, sub_1402B803C, sub_1402C1CEC, sub_14036C198
- **Callees:** Input_ClearActionRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Empties all 256 action rows of the input module for this frame, so that no screen sees a button any more.

## Behavior

- V: `state` is the input module + 8. It calls Input_ClearActionRow for the actions 0 to 255 and zeroes the 8 bytes of direction flags at +13,640.
- V: the state of the devices the module keeps in front of the rows (mouse, keys, pad) is not touched; PadState_Clear and sub_1400F11D8 do that.
- V: screens call it behind an input they have taken, so that nothing behind them takes it a second time (the confirm window, the tavern's top page, the title screens).

## State touched

- Calls: [Input_ClearActionRow](Input_ClearActionRow.md)

## Referenced by

- Called by: [TavernTop_OnInput](TavernTop_OnInput.md)

## Notes

Was sub_1400F10EC.

## Open questions

None recorded.
