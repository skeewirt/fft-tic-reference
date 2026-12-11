# ConfigMenu_MapValuesToOptionIndices

- **Address:** `0x1401B6E00`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_MapValuesToOptionIndices(UIAddonFFTOConfig *addon, int *out)`
- **Callers:** the add-on's settings snapshot code (not followed)
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByIndex, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns the settings' stored values into option indices: walks the 61 ConfigItem rows and writes one dword per row into a 61-dword output array.

## Behavior

- V: loops over ConfigItem ids 0..60 (the loop ends at 0x3D).
- V: for item 4 and item 5 it compares the current value with the value (+4) of each row of ConfigItemTextLanguage (260) / ConfigItemVoiceLanguage (259); when no row matches it takes the default option key from the item's ConfigItem row +0x0C (default_option); the output is the option index found.
- V: every other item's value is copied to the output unchanged.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_ConfigData](../globals/g_ConfigData.md)

## Notes

Reads ConfigItem +0x0C for items 4 and 5 and the language option tables' +4. Name is ours.

## Open questions

? which caller uses the array.
