# Input_RemapButtonForKeyboardType

- **Address:** `0x1400F20C0`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `unsigned Input_RemapButtonForKeyboardType(InputModule *m, unsigned code)`
- **Callers:** Config_ResolveSettingValue (setting id 47), Input_RemapBindingsToKeyboardType
- **Callees:** UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Remaps one input code through the UIKeyboardType rows of the current layout kind.

## Behavior

- V: when m byte +13726 (layout kind) is not 1: gets the UIKeyboardType (327) row keyed by the layout kind and the row keyed 1; scans the five words at +8..+0x18 (key_code..key_code_5; the code indexes them as +8 + 4 * i) of the base row for the low word of the code; returns the matching word of the layout row with the code's high 16 bits kept.
- V: otherwise the code is returned unchanged.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)
- Reads: [g_InputModule](../globals/g_InputModule.md)

## Referenced by

- Called by: [Config_ResolveSettingValue](Config_ResolveSettingValue.md)

## Notes

Name is ours. Rows are keyed 1..6; UIKeyboardType +4 (a string) is never read.

## Open questions

None recorded.
