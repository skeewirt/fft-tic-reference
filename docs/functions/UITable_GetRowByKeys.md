# UITable_GetRowByKeys

- **Address:** `0x1403DBCE4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char *UITable_GetRowByKeys(int tableId, unsigned int key1, unsigned int key2)`
- **Callers:** EquipDetail_Refresh, GuideWindow_ShowPage, sub_1400F7378, sub_1400F74F4, sub_14011C940, sub_140125F38 and about fifteen more game-data readers
- **Callees:** NxdRegistry_Find, sub_1403D3A10, NxdTable_GetEntryByKeys2, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The row of (key1, key2) of a double-keyed table (for a triple-keyed table: the first leaf of child (key1, key2)), looked up by table id; its data pointer, or null.

## Behavior

- V: same registry, type (2 or 3) and state checks as UITable_GetRowCount. The entry is NxdTable_GetEntryByKeys2(table, key1, key2) (a binary search of the bound entries by the key pair); null returns null; first qword negative returns unk_1406F5ED0; else NxdEntry_GetRow(entry).
- V: unlike UITable_GetRowByIndex there is no count check: key2 is a key, not a position.
- V: GuideWindow_ShowPage reads GuidePage-en (table 188) with (guide, page) through it.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [CharaColorSkin_Resolve](CharaColorSkin_Resolve.md), [GuideEntry_Fill](GuideEntry_Fill.md), [GuideLessonView_ShowPage](GuideLessonView_ShowPage.md), [GuideList_DrawRow](GuideList_DrawRow.md), [GuideTipView_ShowPage](GuideTipView_ShowPage.md), [GuideWindow_OnCommand](GuideWindow_OnCommand.md), [GuideWindow_ShowPage](GuideWindow_ShowPage.md), [PoachList_ApplySort](PoachList_ApplySort.md), [ShopList_GetSortType](ShopList_GetSortType.md), [StatusScreen_BuildSkinList](StatusScreen_BuildSkinList.md), [UnitCard_ShowChangedParams](UnitCard_ShowChangedParams.md), [WorldMapScreen_SetProgress](WorldMapScreen_SetProgress.md), [WorldMapScreen_StepRouteWalk](WorldMapScreen_StepRouteWalk.md), [sub_1400F7378](sub_1400F7378.md)
- Observed behaviours: [NxdTablesLoadedButNeverFetched](../behaviors/NxdTablesLoadedButNeverFetched.md)

## Notes

X6 (2026-10-30) decoded the callee and named it (IDB: sub_1403DBCE4).

## Open questions

None recorded.
