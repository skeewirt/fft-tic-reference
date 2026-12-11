# ConfigSetting17_GetMappedMode

- **Address:** `0x1401C6330`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int ConfigSetting17_GetMappedMode(void)`
- **Callers:** not followed
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the three-way value of settings row 17, remapped to the engine's order.

## Behavior

- V: reads ConfigItem row 17's +0x0C (default_option) as a key of the option table with id 265, then that table row's +4 (value); maps 0 / 1 / 2 to 1 / 0 / 2 and returns it.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Notes

Name is ours. The same table (265) supplies row 17's help text in ConfigMenu_SetHelpText (+0x0C).

## Open questions

? what setting row 17 is.
