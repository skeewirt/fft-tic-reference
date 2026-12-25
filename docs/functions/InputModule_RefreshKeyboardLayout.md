# InputModule_RefreshKeyboardLayout

- **Address:** `0x1400F1EFC`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `void InputModule_RefreshKeyboardLayout(InputModule *m)`
- **Callers:** not followed
- **Callees:** UITable_GetRow, sub_14001E7E0, sub_140079090, sub_1400F2550

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks the input-device layout kind from the connected device id.

## Behavior

- V: when the dword at m +13736 (the last device id) changes, formats the id of the connected device as '#%08X' and searches UIKeyboardLayout (328) rows by their +8 (layout_name) string (sub_140079090); the first match wins, otherwise row 0.
- V: writes the chosen row's +0x0C (layout_id) into byte m +13726 (0x1400F1FC6 for row 0, 0x1400F2001 for a match) and the id into +13736, then calls sub_1400F2550.
- V: the row's +8 string is read at 0x1400F1F8B and +0x0C at 0x1400F1F84 / 0x1400F1FB8.

## State touched

- Calls: [UITable_GetRow](UITable_GetRow.md)
- Writes: [g_InputModule](../globals/g_InputModule.md)

## Referenced by

- Called by: [InputModule_FillActionRows](InputModule_FillActionRows.md)
- Observed behaviours: [UIKeyDefineIsAPerDeviceGlyphTable](../behaviors/UIKeyDefineIsAPerDeviceGlyphTable.md)
- Resolves registries: [InputLayoutKind](../registries/InputLayoutKind.md)

## Notes

Name is ours. The stored layout kind (2, 3 or 4 in the stock rows) selects the UIKeyDefine column that InputGlyph_GetKeyGlyph uses.

## Open questions

? what sub_1400F2550 rebuilds after a layout change.
