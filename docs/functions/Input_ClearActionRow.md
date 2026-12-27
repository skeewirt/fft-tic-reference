# Input_ClearActionRow

- **Address:** `0x1400F1124`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `char Input_ClearActionRow(void *state, unsigned int action)`
- **Callers:** Input_ClearActionRows, InputModule_FillActionRows, Input_PauseFor, ConfirmWindow_OnInputNoOptions, sub_1400F1278, sub_1400F144C, sub_1400FC524, sub_1401585EC, sub_1401937B0, sub_140193894, sub_14019CDA8, sub_1402AB47C
- **Callees:** sub_1400F105C, sub_1400F1098

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Empties one action's row, and with it every other row that is bound to the same button or key.

## Behavior

- V: when one of the pad binding's flags is set (+1361 to +1364, +1366) sub_1400F105C clears them in all rows with the same binding word (+1352).
- V: the same for each of the two key bindings (sub_1400F1098).

## Referenced by

- Called by: [Input_ClearActionRows](Input_ClearActionRows.md)

## Notes

Was sub_1400F1124.

## Open questions

None recorded.
