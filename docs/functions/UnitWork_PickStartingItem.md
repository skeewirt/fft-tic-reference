# UnitWork_PickStartingItem

- **Address:** `0x140277F10`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `uint8_t UnitWork_PickStartingItem(void *work, uint8_t kind_flag, uint8_t weapon_flags, uint8_t category)`
- **Callers:** UnitWork_ApplyStartingEquipment
- **Callees:** Item_GetRecord, Item_GetWeaponRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Chooses one item id for a starting-equipment slot: it scans one item kind's id range, keeps the ids the unit may use at its level (the strongest it meets first, and what follows it at or below that level), and returns one of them at random, or 0xFE when nothing qualifies.

## Behavior

- V: each candidate record is rejected when its slot-flags byte +3 has bit 2 set (the "skip in best-equipment" flag).
- V: when the fourth argument (a category) is not 0xFF the record equip-category byte +5 must equal it.
- V: the record level byte +2 must not exceed the unit level at work +0x29.
- V: the unit equipment bits at work +0x52 are tested against the record equip-category byte +5, so an item the job cannot equip is skipped.
- V: when the third argument is non-zero it is a mask tested against the flags of the weapon record byte +1 (UnitWork_ApplyStartingEquipment passes 0x04 for a Doublehand unit's right hand and 0x08 for a Dual Wield unit's hands).
- V: accepted ids are collected on the stack and one is chosen with the global random state at 0x1408E5FC8; the function returns 0xFE when the list is empty.
- V: the second argument is the item kind's flag (the item record's +3 bits): 0x80 weapons (ids 1..127), 0x40 shields (128..143), 0x20 heads (144..171), 0x10 bodies (172..207), 0x08 accessories (208..239); any other value scans 0..255. Ids from 256 are never scanned.
- V: the list restarts at each candidate whose level is above the highest level met so far (that candidate becomes entry 0 and the new highest); a candidate at or below the highest is appended. So the list holds the candidate that set the highest level and every candidate scanned after it at or below that level; candidates scanned before it are dropped.
- V: the pick is one entry of that list, uniform: index = ((random & 0x7FFF) x count) >> 15, the random word advanced once per call (a xorshift on the state at 0x1408E5FC8).
- I: with the stock tables, where a kind's ids mostly rise in level, the choice falls on the strongest items the unit's level allows, a few weaker ones that come after them in id order included.
- ?: what the two 16-bit words written to the global random state represent; the same state is advanced on every call.

## State touched

- Calls: [Item_GetRecord](Item_GetRecord.md), [Item_GetWeaponRecord](Item_GetWeaponRecord.md)

## Referenced by

- Called by: [UnitWork_ApplyStartingEquipment](UnitWork_ApplyStartingEquipment.md)
- Observed behaviours: [StartingGearIsOneByte](../behaviors/StartingGearIsOneByte.md)

## Notes

Whole function read (415 bytes). Only called from the starting-equipment walk.

## Open questions

None recorded.
