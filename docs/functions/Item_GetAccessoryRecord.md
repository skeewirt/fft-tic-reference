# Item_GetAccessoryRecord

- **Address:** `0x1402B8DA0`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `const uint8_t *Item_GetAccessoryRecord(uint16_t item)`
- **Callers:** 7 functions, 8 call sites (Unit_LoadEquipmentAndEvade, sub_14028B354, sub_140286C8C ...)
- **Callees:** Item_CategoryFirstId, Item_FindCategoryIndex

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the 2-byte accessory sub-record (copied into the unit's evade group), or null when the item is not of this kind.

## Behavior

- V: calls Item_CategoryFirstId(id) and computes index = id - that first id (16-bit); then calls Item_FindCategoryIndex(id) again; -1 returns 0.
- V: kind = g_ItemCategoryType[category]; kinds 3 and 8 select the tables 0x14080FB30 (ids 0xD0..0xEF) and 0x140673674 (id 0x104); element size 2, index = id - first id of the kind; any other kind returns null.
- V: relies on the callees leaving r9 and r10 untouched (it keeps the id in r9 and the index in r10 across both calls); the stock callees only touch rax, rcx, rdx and r8.
- V (2026-12-11): named Item_GetAccessoryRecord. Byte +0 is the accessory's physical evade (Formula_LoadEvadeBytes, evade byte 0), byte +1 its magic evade (Formula_MagicEvadeGate, evade byte 0).

## State touched

- Calls: [Item_CategoryFirstId](Item_CategoryFirstId.md), [Item_FindCategoryIndex](Item_FindCategoryIndex.md)

## Referenced by

- Called by: [Formula_LoadEvadeBytes](Formula_LoadEvadeBytes.md), [Formula_MagicEvadeGate](Formula_MagicEvadeGate.md), [Unit_LoadEquipmentAndEvade](Unit_LoadEquipmentAndEvade.md), [sub_1400FB93C](sub_1400FB93C.md), [sub_140286C8C](sub_140286C8C.md), [sub_14028B354](sub_14028B354.md), [sub_140396984](sub_140396984.md)
- Reads tables: [ItemAccessoryRecords](../tables/ItemAccessoryRecords.md), [ItemAccessoryRecordsHigh](../tables/ItemAccessoryRecordsHigh.md), [ItemCategoryTypes](../tables/ItemCategoryTypes.md)

## Notes

- Proposed name: Item_GetAccessoryRecord. The two tables of each accessor are separate arrays (the high one serves the ids above 0xFF).

## Open questions

None recorded.
