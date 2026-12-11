# LoreDictionary_SetCategoryTabs

- **Address:** `0x1401723D8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void LoreDictionary_SetCategoryTabs(void *screen)`
- **Callers:** sub_1401703C0
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByIndex, NxdEntry_GetRow, GUITextNode_SetTextExpandedTemp, GUITabButton_Select

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the three category tab buttons of the lore dictionary from the first rows of LoreDictionaryCategory.

## Behavior

- V: walks the first rows (up to 3) of LoreDictionaryCategory (nxd 246) by index, sets each tab node's text to the string at the dword offset +12 of the row (column category) and selects the tab through GUITabButton_Select. Only +12 is read from the row.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [GUITextNode_SetTextExpandedTemp](GUITextNode_SetTextExpandedTemp.md), [GUITabButton_Select](GUITabButton_Select.md)

## Notes

Name is ours. Reads LoreDictionaryCategory +12.

## Open questions

None recorded.
