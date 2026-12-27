# PadState_Clear

- **Address:** `0x14001CFBC`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `void PadState_Clear(void *pad)`
- **Callers:** sub_14001F79C, sub_14001F9D8, sub_14001FC5C, sub_14002E9AC, sub_1400F11D8, InputModule_FillActionRows
- **Callees:** sub_14001CFF8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets a pad's state to nothing pressed and both sticks at rest.

## Behavior

- V: `pad` is the pad's part of a device state (state +1224: the button word, then the four stick bytes).

## Notes

Was sub_14001CFBC.

## Open questions

None recorded.
