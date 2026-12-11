# Item_GetShieldRecord

- **Address:** `0x1402B8CD4`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `const uint8_t *Item_GetShieldRecord(uint16_t item)`
- **Callers:** 8 functions, 12 call sites (Unit_LoadEquipmentAndEvade, sub_1400FB93C, sub_140286C8C ...)
- **Callees:** Item_CategoryFirstId, Item_FindCategoryIndex

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the 2-byte shield sub-record (copied into the unit's evade group, I: physical / magic evade), or null when the item is not of this kind.

## Behavior

- V: calls Item_CategoryFirstId(id) and computes index = id - that first id (16-bit); then calls Item_FindCategoryIndex(id) again; -1 returns 0.
- V: kind = g_ItemCategoryType[category]; kinds 1 and 6 select the tables 0x14080FA90 (ids 0x80..0x8F) and 0x140672764 (kind 6 has no ids); element size 2, index = id - first id of the kind; any other kind returns null.
- V: relies on the callees leaving r9 and r10 untouched (it keeps the id in r9 and the index in r10 across both calls); the stock callees only touch rax, rcx, rdx and r8.
- V (2026-12-11): named Item_GetShieldRecord. Byte +0 is the shield's physical evade (Formula_LoadEvadeBytes, evade byte 1 or 2 by the hand), byte +1 its magic evade (Formula_MagicEvadeGate, the same bytes), both percentages rolled by Formula_EvadeRoll.

## State touched

- Calls: [Item_CategoryFirstId](Item_CategoryFirstId.md), [Item_FindCategoryIndex](Item_FindCategoryIndex.md)

## Referenced by

- Called by: [Formula_LoadEvadeBytes](Formula_LoadEvadeBytes.md), [Formula_MagicEvadeGate](Formula_MagicEvadeGate.md), [Item_GetMenuField](Item_GetMenuField.md), [Unit_LoadEquipmentAndEvade](Unit_LoadEquipmentAndEvade.md), [sub_1400FB93C](sub_1400FB93C.md), [sub_140286C8C](sub_140286C8C.md), [sub_14028B354](sub_14028B354.md), [sub_140396984](sub_140396984.md)
- Reads tables: [ItemCategoryTypes](../tables/ItemCategoryTypes.md), [ItemKind6Records](../tables/ItemKind6Records.md), [ItemShieldRecords](../tables/ItemShieldRecords.md)

## Notes

- Proposed name: Item_GetShieldRecord. The two tables of each accessor are separate arrays (the high one serves the ids above 0xFF).

## Open questions

None recorded.
