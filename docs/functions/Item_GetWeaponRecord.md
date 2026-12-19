# Item_GetWeaponRecord

- **Address:** `0x1402B8C74`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `const uint8_t *Item_GetWeaponRecord(uint16_t item)`
- **Callers:** 35 functions, 48 call sites (Unit_LoadEquipmentAndEvade, EquipDetail_Refresh, sub_1403099B0, sub_14027EFC0, sub_140277F10 ...)
- **Callees:** Item_CategoryFirstId, Item_FindCategoryIndex

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the 8-byte weapon sub-record (I: range, attack flags, formula, -, power, evade, element, status effect), or null when the item is not of this kind.

## Behavior

- V: calls Item_CategoryFirstId(id) and computes index = id - that first id (16-bit); then calls Item_FindCategoryIndex(id) again; -1 returns 0.
- V: kind = g_ItemCategoryType[category]; kinds 0 and 5 select the tables 0x14080F690 (ids 0x00..0x7F) and 0x140680500 (ids 0x100, 0x101); element size 8, index = id - first id of the kind; any other kind returns null.
- V: relies on the callees leaving r9 and r10 untouched (it keeps the id in r9 and the index in r10 across both calls); the stock callees only touch rax, rcx, rdx and r8.
- V: over the 35 callers the 8-byte sub-record is read at +0 (0x14027F033, BattleRange_MarkWeaponReach), +1 (0x1402271C1 and 0x1402271D0, sub_140226E44), +2 (0x140309ED8, Battle_ResolveAction, and two more sites) and +7 (0x1400FA84A, which indexes the added-effect records); Battle_ResolveAction also copies the whole 8 bytes, and of that copy bytes +4 and +6 are read by the formulas.
- V (2026-12-11): named Item_GetWeaponRecord. Byte +5 is the weapon's evade: Formula_LoadEvadeBytes puts it in a hand's evade byte instead of the shield's when the target may parry (its +0x97 bit 0x40 and Unit_GetActionGateState == 0); byte +1 bit 0x01 = two-handed, 0x04 = may be held in both hands (Hands_IsTwoHandGrip), bits 0xE0 the reach shape (BattleRange_MarkWeaponReach).

## State touched

- Calls: [Item_CategoryFirstId](Item_CategoryFirstId.md), [Item_FindCategoryIndex](Item_FindCategoryIndex.md)

## Referenced by

- Called by: [Action_BuildCurrentAction](Action_BuildCurrentAction.md), [BattleAct_SetupEffect](BattleAct_SetupEffect.md), [BattleRange_MarkWeaponReach](BattleRange_MarkWeaponReach.md), [Battle_ResolveAction](Battle_ResolveAction.md), [EffectSequence_AddWeaponHit](EffectSequence_AddWeaponHit.md), [EquipDetail_SetHelpText](EquipDetail_SetHelpText.md), [Formula_LoadEvadeBytes](Formula_LoadEvadeBytes.md), [Hands_IsTwoHandGrip](Hands_IsTwoHandGrip.md), [Item_GetMenuField](Item_GetMenuField.md), [Reaction_PreviewOnHit](Reaction_PreviewOnHit.md), [UnitWork_ApplyStartingEquipment](UnitWork_ApplyStartingEquipment.md), [UnitWork_PickStartingItem](UnitWork_PickStartingItem.md), [Unit_ListThrowableItems](Unit_ListThrowableItems.md), [Unit_LoadEquipmentAndEvade](Unit_LoadEquipmentAndEvade.md), [sub_1400FA7AC](sub_1400FA7AC.md), [sub_1400FB93C](sub_1400FB93C.md), [sub_140226E44](sub_140226E44.md), [sub_140280170](sub_140280170.md), [sub_140286C8C](sub_140286C8C.md), [sub_1402875A4](sub_1402875A4.md), [sub_140287D9C](sub_140287D9C.md), [sub_140288788](sub_140288788.md), [sub_14028B354](sub_14028B354.md), [sub_1402C4D1C](sub_1402C4D1C.md), [sub_1402DE564](sub_1402DE564.md), [sub_1402FE1D0](sub_1402FE1D0.md), [sub_1403099B0](sub_1403099B0.md), [sub_140316C90](sub_140316C90.md), [sub_14033B420](sub_14033B420.md), [sub_140396984](sub_140396984.md), [sub_140396D08](sub_140396D08.md)
- Observed behaviours: [ItemRecordBytesAndTheirReaders](../behaviors/ItemRecordBytesAndTheirReaders.md), [WeaponFormulaByteSingleValueTests](../behaviors/WeaponFormulaByteSingleValueTests.md)
- Reads tables: [ItemCategoryTypes](../tables/ItemCategoryTypes.md), [ItemWeaponRecords](../tables/ItemWeaponRecords.md), [ItemWeaponRecordsHigh](../tables/ItemWeaponRecordsHigh.md)

## Notes

- Proposed name: Item_GetWeaponRecord. The two tables of each accessor are separate arrays (the high one serves the ids above 0xFF).

## Open questions

None recorded.
