# KeyBinding_TryAcceptKey

- **Address:** `0x14029EF14`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool KeyBinding_TryAcceptKey(KeyAssignScreen *screen, int *result, int key)`
- **Callers:** the key-binding screen's input code (not followed)
- **Callees:** UITable_GetRow, sub_140152494

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tests a pressed key against the key-binding screen: refuses a key that cannot be bound and reports where an accepted key is already used.

## Behavior

- V: fetches the UIKeyDefine row (35) of the key; no row returns 0.
- V: searches the 11 binding slots (the dwords at g_ConfigData +132.. i.e. +128 + 4 * i, i = 1..11) for the key; the slot found (or 0xFF) is compared with the screen's selected slot (+446).
- V: when the row byte +0x1C (bindable) is 0 the key is refused: a sound request (sub_140152494 with 3000) unless the key is 161, and the function returns 1 without a result.
- V: otherwise result[0] = 1 when the key is unused or already on the selected slot, 2 when another slot holds it; result[1] = the key.

## State touched

- Calls: [UITable_GetRow](UITable_GetRow.md)
- Reads: [g_ConfigData](../globals/g_ConfigData.md)

## Referenced by

- Observed behaviours: [SettingsAndUiTableColumnsNothingReads](../behaviors/SettingsAndUiTableColumnsNothingReads.md), [UIKeyDefineIsAPerDeviceGlyphTable](../behaviors/UIKeyDefineIsAPerDeviceGlyphTable.md)

## Notes

Name is ours. UIKeyDefine +0x1C is the only column of the row this function reads (0x14029EF7F).

## Open questions

? what result 2 triggers (a swap or a question) on the screen.
