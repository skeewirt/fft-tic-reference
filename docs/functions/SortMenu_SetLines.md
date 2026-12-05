# SortMenu_SetLines

- **Address:** `0x1402AA524`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SortMenu_SetLines(void *menu, int key)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the title lines (up to five) of the sort menu from a UIMenuSortList set.

## Behavior

- V: the UIMenuSortList table is read through the cache qword_143CDA2B0; each line's title is the row's ui_text (+0x4).

## State touched

- Reads: [g_UIMenuSortListTable](../globals/g_UIMenuSortListTable.md)

## Notes

The row's sort_type (+0xC) is read by ShopList_GetSortType (shop: row (3 buy or 4 sell, chosen line)), sub_140134DA8 (row (owner +432, line)) and PoachList_ApplySort (0 by poach id ascending; 1 by price (buy) or sell price (sell) descending; 5 by held count descending, ties by poach id; 9 -> sub_1401CAFE0, 10 -> sub_1401CB130).

## Open questions

None recorded.
