# EquipItemList_Build

- **Address:** `0x1403368C0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `uint8_t EquipItemList_Build(uint32_t tab)`
- **Callers:** sub_1403358FC (and a data table at 0x143D3E35C)
- **Callees:** sub_1400ED3E8, SubTab_LastIndex, Inventory_BuildEquipList, ItemOrder_FilterList, sub_1400ED328, EquipItemList_FillEntry, StatusScreen_RefreshList, sub_140335604

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the Equip & Abilities card's equipment list for the card row's slot kind and tab, in the saved item order, and fills its rows.

## Behavior

- V: the kind is sub_1400ED3E8 (the card row); it builds only for a kind below 5. For the hands (kind 0, 1) a tab other than 2 selects category tab + 5 (the weapon / shield tabs of Inventory_BuildEquipList).
- V: Inventory_BuildEquipList(g_SelectedUnitIndex, -1, category, g_MenuList, mode) with mode 2 on the slot's last tab (SubTab_LastIndex), else 1; then ItemOrder_FilterList with the kind's order list (tbl_ItemEquipmentOrderListPointers[kind - 1], kind 0 using entry 0).
- V: sub_1400ED328 gets the count; each row is filled by EquipItemList_FillEntry; then StatusScreen_RefreshList on the Status screen's list object and sub_140335604 with its child's dword +10108.

## State touched

- Calls: [sub_1400ED3E8](sub_1400ED3E8.md), [SubTab_LastIndex](SubTab_LastIndex.md), [Inventory_BuildEquipList](Inventory_BuildEquipList.md), [ItemOrder_FilterList](ItemOrder_FilterList.md), [sub_1400ED328](sub_1400ED328.md), [EquipItemList_FillEntry](EquipItemList_FillEntry.md), [StatusScreen_RefreshList](StatusScreen_RefreshList.md), [sub_140335604](sub_140335604.md)
- Reads: [g_MenuList](../globals/g_MenuList.md)
- Writes: [g_MenuList](../globals/g_MenuList.md)

## Referenced by

- Observed behaviours: [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md)
- Reads tables: [EquipmentOrderListPointers](../tables/EquipmentOrderListPointers.md)

## Notes

Was sub_1403368C0 (hand-written sheet replaced). Read in IDA (2026-12-11).

## Open questions

? what the tab argument is in play (hand rows: weapon or shield).
