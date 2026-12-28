# PoachList_ApplySort

- **Address:** `0x1401B011C`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachList_ApplySort(PoachScreen *screen, bool buy)`
- **Callers:** sub_1401AEEF0, sub_1401AF7CC, sub_1401AFC20, sub_1401AFDE4
- **Callees:** sub_1402AA904, UITable_GetRowByKeys, sub_1401CAFE0, sub_1401CB130

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sorts the Poachers' Den list (48-byte PoachListEntry records) by the sort type of the line chosen in the buy or sell sort menu.

## Behavior

- V: the list is the vector at screen +144 / +152 (48-byte entries); an empty list returns at once.
- V: buy (argument non-zero) reads the sort menu at screen +112 (its cursor through sub_1402AA904 on menu +2152, its set key at menu +2536); sell reads the menu at screen +120 (cursor on +2176, set key at +2560). The UIMenuSortList row (43, set, line) gives sort_type (+0xC); a missing row sorts nothing.
- V: sort_type 0: insertion sort by poach_id (+24) ascending.
- V: sort_type 1: by price (+32) descending for the buy list, by sell_price (+36) descending for the sell list; ties by poach_id ascending.
- V: sort_type 5: by held_count (+28) descending, ties by poach_id ascending.
- V: sort_type 9 calls sub_1401CAFE0 (the PoachItem sort_name order) and 10 calls sub_1401CB130 on the list object at screen +136; any other type sorts nothing.

## State touched

- Calls: [UITable_GetRowByKeys](UITable_GetRowByKeys.md), [sub_1401CAFE0](sub_1401CAFE0.md)
- Reads: [PoachListEntry](../structs/PoachListEntry.md)
- Writes: [PoachListEntry](../structs/PoachListEntry.md)

## Referenced by

- Called by: [PoachersDen_AfterProcess](PoachersDen_AfterProcess.md), [PoachersDen_AfterSale](PoachersDen_AfterSale.md), [PoachersDen_RouteInput](PoachersDen_RouteInput.md)

## Notes

The entry offsets are those of the structure PoachListEntry. I: the flag is 1 for the buy list because the buy sort uses price and the sell sort sell_price.

## Open questions

None recorded.
