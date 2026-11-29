# Item_MenuCategory

- **Address:** `0x1402890C0`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `int Item_MenuCategory(uint16_t item)`
- **Callers:** Shop_BuildItemList and the inventory lists
- **Callees:** Item_IsInCategory

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The menu category of an item (0..5): the group the shop and inventory lists filter by.

## Behavior

- V: tests the item (low 10 bits) with Item_IsInCategory against categories 0, 1, 2, 3, 4 and 5 in turn: category 0 (weapons) gives 0, 1 (the second weapon range) gives 5, 2 (shields) gives 1, 3 (head) gives 2, 4 (body) gives 3, 5 (accessories) gives 4.
- V: an item in none of them (consumables, ids with no category) gives 5, the same group as the second weapon range.
- V: Item_IsInCategory treats category c and c + 7 as one family, so the high ids follow their low category.
- V: Shop_BuildItemList compares this value with the pair its category argument selects (0 or 1: menu categories 0 and 1 together; 2, 3, 4: one each; 5: 0; 6: 1; 7: 5).

## State touched

- Calls: [Item_IsInCategory](Item_IsInCategory.md)

## Referenced by

- Called by: [Inventory_BuildEquipList](Inventory_BuildEquipList.md), [ItemOrder_SyncGroup](ItemOrder_SyncGroup.md), [Item_CanUnitEquip](Item_CanUnitEquip.md), [Item_CanUnitEquipPreview](Item_CanUnitEquipPreview.md), [Item_GetMenuField](Item_GetMenuField.md), [Shop_BuildItemList](Shop_BuildItemList.md), [sub_1401AEEF0](sub_1401AEEF0.md), [sub_140286070](sub_140286070.md), [sub_1402A6710](sub_1402A6710.md), [sub_14039684C](sub_14039684C.md), [sub_140396FEC](sub_140396FEC.md)
- Resolves registries: [ItemCategories](../registries/ItemCategories.md)

## Notes

The name was given earlier in the IDB; the sheet is new.

## Open questions

None recorded.
