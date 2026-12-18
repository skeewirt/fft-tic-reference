# UIListGadget_SetCount

- **Address:** `0x14028D7BC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIListGadget_SetCount(UIListGadget *gadget, int n)`
- **Callers:** ConfigMenu_ShowTab
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the row count, scrolls to the top and redraws.

## Behavior

- V: read from the decompilation.

## Referenced by

- Called by: [BgmMode_OnTabButton](BgmMode_OnTabButton.md), [ConfigMenu_FillCategoryRows](ConfigMenu_FillCategoryRows.md), [ConfigMenu_ShowTab](ConfigMenu_ShowTab.md), [EquipAbilityList_ShowEntryDetail](EquipAbilityList_ShowEntryDetail.md), [GuideMenu_ShowPage](GuideMenu_ShowPage.md), [JobChangeAddon_OpenAbilityTab](JobChangeAddon_OpenAbilityTab.md), [JobCommandList_SetRecord](JobCommandList_SetRecord.md), [JobPageList_AddRow](JobPageList_AddRow.md), [StatusPanel_ShowSlotDetail](StatusPanel_ShowSlotDetail.md), [WorldMapBaseList_ClearRecords](WorldMapBaseList_ClearRecords.md), [WorldMapBaseList_SelectTab](WorldMapBaseList_SelectTab.md)

## Open questions

None recorded.
