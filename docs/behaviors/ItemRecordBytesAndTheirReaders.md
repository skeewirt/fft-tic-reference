# ItemRecordBytesAndTheirReaders

- **Kind:** observed behaviour
- **Scope:** engine (item tables)
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [ItemRecords](../tables/ItemRecords.md), [ItemWeaponRecords](../tables/ItemWeaponRecords.md), [ItemChemistRecords](../tables/ItemChemistRecords.md), [Item_GetRecord](../functions/Item_GetRecord.md), [Item_GetWeaponRecord](../functions/Item_GetWeaponRecord.md), [sub_1402B8E04](../functions/sub_1402B8E04.md), [Unit_LoadEquipmentAndEvade](../functions/Unit_LoadEquipmentAndEvade.md), [Battle_ResolveAction](../functions/Battle_ResolveAction.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which bytes of the 12-byte item record, the 8-byte weapon sub-record and the 3-byte chemist sub-record the game reads, and the one place where a census by record pointer is easy to get wrong.

## Behavior

- V: the item record accessor has no range check: ids below 0x100 use the first table and others the second table by 12 times the id; its 79 callers read +0 (icon palette), +1, +2 (level), +3, +5, +7, +8 (price, a word) and +10; bytes +4, +6, +9 and +11 are read by none.
- V: the weapon sub-record accessor serves only item kinds 0 and 5; its 35 callers read +0 (reach), +1 (shape flags), +2 (formula), +7 (the added-effect index, one read) and copy the whole 8 bytes in Battle_ResolveAction to the formula block, whose copy is read at +1, +2, +4 and +6; +0, +3, +5 and +7 of that copy are read by nothing.
- V: Unit_LoadEquipmentAndEvade holds the item record and then the weapon sub-record in one local pointer, so its read at 0x1402779D7 (+4) is a weapon sub-record read, not an item record read.
- V: the chemist sub-record's byte +0 (the formula) is read in Battle_ResolveAction at 0x140309E83 and byte +1 at 0x1401F9CE9 (sub_1401F9CC4).

## Notes

Detail and evidence: the sheets Item_GetRecord, Item_GetWeaponRecord (Item_GetWeaponRecord), Item_GetChemistRecord (sub_1402B8E04) and Unit_LoadEquipmentAndEvade.

## Open questions

None recorded.
