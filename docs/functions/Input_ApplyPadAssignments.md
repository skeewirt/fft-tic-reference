# Input_ApplyPadAssignments

- **Address:** `0x1400F2344`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Input_ApplyPadAssignments(void)`
- **Callers:** not followed
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByIndex, NxdTable_GetEntryByKeys2, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies the settings screen's pad button choices to the input module's action rows.

## Behavior

- V: for each ConfigPadList row, when the config dword g_ConfigData[0x40 + 4 * i] (i counts the add-on's 12-slot table) is non-zero it fetches the ConfigPadAssign row by the two keys (ConfigPadList +0x0C config_pad_assign, the chosen value) and copies the per-button ids into the six-dword records at +1360 of the input module.
- V: ConfigPadList +4 (button_ids, an array) is read at 0x1400F24F3 and ConfigPadAssign +4 first at 0x1400F24C4 in the same block.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_ConfigData](../globals/g_ConfigData.md)
- Writes: [g_InputModule](../globals/g_InputModule.md)

## Notes

Name is ours. Reads ConfigPadList and ConfigPadAssign rows; writes the action rows (record InputActionRow in g_InputModule +1360).

## Open questions

None recorded.
