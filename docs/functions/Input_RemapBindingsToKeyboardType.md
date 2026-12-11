# Input_RemapBindingsToKeyboardType

- **Address:** `0x1400F200C`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `void Input_RemapBindingsToKeyboardType(InputModule *m)`
- **Callers:** not followed
- **Callees:** UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Remaps every 16-bit key binding of the input rows from the base keyboard layout to the selected keyboard type.

## Behavior

- V: for each binding word it calls the same remap as Input_RemapButtonForKeyboardType; the five key codes at UIKeyboardType +8..+0x18 of row 1 and of the selected row are loaded in the loop at 0x1400F2070.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)
- Reads: [g_InputModule](../globals/g_InputModule.md)

## Notes

Name is ours.

## Open questions

None recorded.
