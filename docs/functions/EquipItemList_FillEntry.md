# EquipItemList_FillEntry

- **Address:** `0x140336664`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void EquipItemList_FillEntry(uint8_t *entry, int index, uint8_t kind)`
- **Callers:** EquipItemList_Build, EquipItemList_BuildSorted, sub_1403331F8
- **Callees:** ShopEntry_InitFromList, Inventory_AddCount, Party_FindItemWearer, sub_140128E9C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills one row of the Equip & Abilities card's equipment list from g_MenuList[index]: the item, its cannot-equip mark, its taken-from-nobody mark and its equipped mark, then hands the row to the list.

## Behavior

- V: ShopEntry_InitFromList(entry, index) puts the item id in the entry's dword +0; byte +24 = bit 0x4000 of the list word (the unit cannot equip it; the test at 0x1403366A1, the store at 0x1403366B4).
- V: byte +25 (unavailable): when the item is not the one in the selected unit's slot word (menu record +84 + 2 * kind) and Inventory_AddCount(id, 0) is 0 (none spare), +25 = bit 15 of Party_FindItemWearer (no other party slot holds it either), else 0.
- V: byte +26 (equipped) = the id equals the slot word; for kind 1 (left hand) with the right-hand-only word +64 set and the left word 0, it compares with the right hand's word (+84) instead.
- V: when the Status screen's list object ([[0x143CD9DA8]+16]+88) answers its vtable +16, the entry goes to sub_140128E9C on its +96 child.

## State touched

- Calls: [ShopEntry_InitFromList](ShopEntry_InitFromList.md), [Inventory_AddCount](Inventory_AddCount.md), [Party_FindItemWearer](Party_FindItemWearer.md)
- Reads: [MenuListWord.cannot_equip](../structs/MenuListWord.md#cannot_equip), [g_MenuList](../globals/g_MenuList.md), [g_PartyUnits](../globals/g_PartyUnits.md)

## Referenced by

- Appears in flows: [ItemMenuListLifecycle](../flows/ItemMenuListLifecycle.md)
- Called by: [EquipItemList_Build](EquipItemList_Build.md), [EquipItemList_BuildSorted](EquipItemList_BuildSorted.md)
- Observed behaviours: [MenuListFlagFlow](../behaviors/MenuListFlagFlow.md)

## Notes

Was sub_140336664 (hand-written sheet replaced; it read the kind byte as a pass-through: it selects the slot word compared). Read whole in IDA (2026-12-11). The slot it compares with is the kind sub_1400ED3E8 gives its callers (the card row of the slot kind); every mark is judged against the menu record word of that kind.

## Open questions

? what the menu record word +64 holds (a right-hand-only weapon id, by the test).
