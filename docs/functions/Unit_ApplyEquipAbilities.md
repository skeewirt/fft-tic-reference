# Unit_ApplyEquipAbilities

- **Address:** `0x14027788C`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `uint8_t Unit_ApplyEquipAbilities(uint8_t *work)`
- **Callers:** UnitWork_BuildFromSave, Unit_BuildFromRecord, UnitWork_BuildPreview, Unit_ReloadFromJobRow, Unit_ReloadFromJobRowEx
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds the item classes that the unit's equip support abilities allow to its equipable-class mask, from one byte of fixed bits.

## Behavior

- V: reads the byte C+152 and, for each of its eight bits, ORs fixed bits into the 5-byte equipable-class mask C+82..86 (class n = bit 7 - n % 8 of byte n / 8, the layout of the job row's equip_flags).
- V: bit 0x80 (tested as the byte's sign, not as a constant) adds classes 20 and 23 (Helmet, Armor; byte C+84 |= 0x09); 0x40 adds class 19 (Shield); 0x20 class 3 (Sword); 0x10 class 5 (Katana); 0x08 class 11 (Crossbow); 0x04 class 15 (Polearm); 0x02 class 6 (Axe); 0x01 class 10 (Gun).
- V: the mapping is code, not a table: each bit is a test and an OR with a constant; every bit of C+152 is used, and no other byte is read.
- V: it only adds bits; the job's own classes are already in the mask when it runs, and it returns the byte it read.
- V: PartyUnit_FillFromWork copies C+82..86 to the party record +115..119, the mask Item_CanUnitEquip tests for the equipment lists and the shops.
- I: C+152 is the first byte of the unit's support ability flags (the eight bits are the eight stock equip support abilities: Equip Heavy Armor, Shields, Swords, Katana, Crossbows, Polearms, Axes, Guns); the next byte, C+153, holds JP Boost (0x40).

## Referenced by

- Called by: [UnitWork_BuildPreview](UnitWork_BuildPreview.md)
- Observed behaviours: [PassiveAbilitiesAreAPerUnitBitMap](../behaviors/PassiveAbilitiesAreAPerUnitBitMap.md)

## Notes

Name is ours (was sub_14027788C). A leaf: whole body read (decompilation and disassembly). Item classes 32..39 (no stock item) can only come from a job row's equip_flags: no ability bit reaches them.

## Open questions

None recorded.
