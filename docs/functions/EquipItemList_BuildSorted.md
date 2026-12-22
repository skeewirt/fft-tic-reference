# EquipItemList_BuildSorted

- **Address:** `0x140336B88`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `uint32_t EquipItemList_BuildSorted(uint32_t sort)`
- **Callers:** sub_1403358FC (and data tables at 0x143D3E368, 0x143D3E374)
- **Callees:** sub_140134DA8, sub_1400ED3E8, sub_1400ED4BC, SubTab_LastIndex, Inventory_BuildEquipList, sub_140286228, EquipItemList_FillEntry

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the Equip & Abilities card's equipment list sorted by the chosen sort, fills its rows, and rewrites the saved item order of all five slot kinds in that sort.

## Behavior

- V: the sort key comes from sub_140134DA8 on the Status screen's object at [[0x143CD9DA8]+16]+120; the kind is sub_1400ED3E8 and the tab sub_1400ED4BC (a kind of 5 or more builds nothing).
- V: Inventory_BuildEquipList as in EquipItemList_Build, then sub_140286228(sort, g_MenuList, 0) and EquipItemList_FillEntry per row.
- V: then for each kind 0..4 it builds that kind's full list (mode 0) into a 146-word stack buffer, sorts it (sub_140286228 with -1) and copies it into the kind's order list (tbl_ItemEquipmentOrderListPointers[kind - 1], kind 0 using entry 0), ended by 255.
- V: the copy into the order list stops only on the 0xFFFF end word of the buffer: it has no length check of its own (the order lists are stock-sized).
- V (seen live 2026-12-14): after the sorted build the list words in g_MenuList end with the word 0xFFFF, as the order buffers do; it does not call sub_1400ED328, so the list keeps the row count it had.

## State touched

- Calls: [sub_140134DA8](sub_140134DA8.md), [sub_1400ED3E8](sub_1400ED3E8.md), [sub_1400ED4BC](sub_1400ED4BC.md), [SubTab_LastIndex](SubTab_LastIndex.md), [Inventory_BuildEquipList](Inventory_BuildEquipList.md), [sub_140286228](sub_140286228.md), [EquipItemList_FillEntry](EquipItemList_FillEntry.md)
- Reads: [g_MenuList](../globals/g_MenuList.md)
- Writes: [g_MenuList](../globals/g_MenuList.md)

## Referenced by

- Observed behaviours: [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md)
- Reads tables: [EquipmentOrderListPointers](../tables/EquipmentOrderListPointers.md)

## Notes

Was sub_140336B88 (hand-written sheet replaced). Read in IDA (2026-12-11).

## Open questions

none (the sorts sub_140286228 offers: record OrderInsideItemGroup).
