# ConfigMenu_FillCategoryRows

- **Address:** `0x1401B7194`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_FillCategoryRows(UIAddonFFTOConfig *addon)`
- **Callers:** ConfigMenu_SelectCategory
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, GUITextNode_SetTextExpandedTemp, UIListGadget_SetCount, UIListGadget_Show

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the list of rows of the current category of the settings screen and shows or refreshes the list gadget.

## Behavior

- V: fetches the ConfigCategory table (249; cache qword_143CDA518, Find at 0x1401B71DD), the row of the category index at addon +1496 (NxdTable_GetRowById 0x1401B71F7, NxdEntry_GetRow 0x1401B7222).
- V: row +0x0C (name_text, read at 0x1401B7230) is resolved through the UI text table (19) and set on a text node (0x1401B724A).
- V: loops row +8 (config_items count, compared at 0x1401B72DC) times: the item id is the dword at row + (dword at row +4) + 4 * i (0x1401B7308); the item's current value is the add-on's value dword at +1248 + 4 * item; each becomes a 12-byte list entry (item id, value, enabled byte 1).
- V: category 15 uses a different list gadget offset than the other categories.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [GUITextNode_SetTextExpandedTemp](GUITextNode_SetTextExpandedTemp.md), [UIListGadget_SetCount](UIListGadget_SetCount.md), [UIListGadget_Show](UIListGadget_Show.md)

## Referenced by

- Called by: [ConfigMenu_SelectCategory](ConfigMenu_SelectCategory.md)

## Notes

Name is ours. The database names this address __multtenpow12_1, a library-helper name that came from a wrong match: the function is a settings-screen reader of ConfigCategory (the table-reader index listed it correctly). Not the same list as ConfigMenu_ShowTab, which builds the tab rows of the add-on's 61-slot item array at +160.

## Open questions

? how this row list differs from ConfigMenu_ShowTab's in use (the two screens' paths were not compared).
