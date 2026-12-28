# UnitWork_ApplyStartingEquipment

- **Address:** `0x140277564`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void UnitWork_ApplyStartingEquipment(void *work, const uint8_t *entry)`
- **Callers:** Unit_BuildFromRecord
- **Callees:** UnitWork_PickStartingItem, Item_GetRecord, Item_GetWeaponRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a unit work record its starting equipment while the unit is built from a spawn entry: the entry's five slot bytes are taken as they are, or (0xFE) chosen by the game's level picker under the hand rules (two-handed weapons, Doublehand, Dual Wield, shields).

## Behavior

- V: the first argument is the 512-byte unit work record and the second the spawn entry (40 bytes) it is built from; the five bytes at entry +0x12..+0x16 (18..22) are the starting ids of head, body, accessory, right hand and left hand.
- V: when work +6 bit 0x20 is set (a monster: Unit_ApplySpawnRecord sets it from the unit marker) the five bytes are copied as they are to the words +0x1A (head), +0x1C (body), +0x1E (accessory), +0x20 (right weapon) and +0x24 (left weapon), with 0xFF written to +0x22 and +0x26; nothing is chosen, so a 0xFE byte is stored as it is.
- V: otherwise a byte of 0xFE asks UnitWork_PickStartingItem to choose. Right hand, in this order until one gives an item: a Doublehand unit (+0x9A bit 0x02) a weapon whose weapon-record flags have 0x04; a Dual Wield unit (+0x9A bit 0x01) a weapon with 0x08; then for each bit of work +0x98 set, a weapon of one category (0x20: 3, 0x10: 5, 0x08: 11, 0x04: 15, 0x02: 6, 0x01: 10); then any weapon the unit may use; nothing left is 0xFF.
- V: the right-hand id goes to the right shield word +0x22 when its item record +3 has 0x40 (a shield), else to +0x20.
- V: left hand: when the right hand holds a weapon and that weapon's record flags have 0x01 or the unit has Doublehand, the left hand stays empty whatever the byte says. Else a 0xFE asks for a weapon with flag 0x08 when the unit has Dual Wield; when that gives nothing (or there is no Dual Wield) a shield of any category when the unit may hold shields (+0x54 bit 0x10: equip category 19), else nothing. The id goes to +0x26 when its record +3 has 0x80 clear (not a weapon), else to +0x24.
- V: the second weapon of a Dual Wield unit is asked for by flag 0x08 alone (0x140277737): whether the first weapon has the flag is not tested.
- V: head: 0xFE asks first for category 20 when +0x98 bit 0x80 is set, then any head; body: first category 23 when +0x98 bit 0x40 is set, then any body; accessory: any. A pick that finds nothing writes 0xFF.
- V: last, every one of the seven words +0x1A..+0x26 that holds 0 becomes 0xFF.
- V: Unit_BuildFromRecord calls it only when its mode is not 130 and work +2 is above 0x13; sub_1402760E8 runs right after it (Unit_LoadEquipmentAndEvade, Unit_ApplyEquipment), so the chosen items count in the unit's derived values at once.
- I: the work +0x98 bits are the eight "Equip" support abilities' bits of the unit's passive map (Unit_ApplyEquipAbilities widens the equipable classes by them); the categories they prefer are the ones those abilities allow.
- ?: whether a setup record with a non-0xFE byte can name an item the unit cannot equip; this body does not test the equip flags for those ids.

## State touched

- Calls: [UnitWork_PickStartingItem](UnitWork_PickStartingItem.md), [Item_GetRecord](Item_GetRecord.md), [Item_GetWeaponRecord](Item_GetWeaponRecord.md)

## Referenced by

- Called by: [Unit_BuildFromRecord](Unit_BuildFromRecord.md)
- Observed behaviours: [PreplacedUnitsStartWithOneByteItems](../behaviors/PreplacedUnitsStartWithOneByteItems.md), [StartingGearIsOneByte](../behaviors/StartingGearIsOneByte.md)

## Notes

Whole function read (806 bytes, single caller; read again 2026-12-11). The entry's five bytes are the ones nxd.OverrideEntryData's head, body, accessory, right_hand and left_hand columns override.

## Open questions

None recorded.
