# PartyUnit_SetAbilityWord

- **Address:** `0x14028916C`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int PartyUnit_SetAbilityWord(int16_t unit, int16_t slot, int16_t id, int regear)`
- **Callers:** PartyMenu_EquipAbilityWord, sub_140366ABC, sub_140366E98, sub_140366FE0
- **Callees:** Party_GetSlotStateSpecial, Party_WriteBackAll, Party_ReturnHandItems, sub_1402875A4, Inventory_AddCount, sub_14031EEA8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores one word in a party unit's ability slots (job command, second command, reaction, support, movement), writes every party unit back to its save record and, when asked, picks the unit's gear again.

## Behavior

- V: returns -2 unless Party_GetSlotStateSpecial(unit) answers 1.
- V: the slots are the words g_PartyUnits[unit] +0x5E + 2 * slot (0 job command +94, 1 second command +96, 2 reaction +98, 3 support +100, 4 movement +102); the word is stored as given, with no range test.
- V: when the record's +375 (active combat set) is not 0xFF and the stored word differs from the new one, +375 becomes 0xFF.
- V: then Party_WriteBackAll (every party unit to its save record, which rebuilds each one's derived values) and Party_ReturnHandItems(unit).
- V: with regear set, unless the unit is 54 or its job (+36) is 93, sub_1402875A4 picks five items; the five current items (+84) go back to the inventory (+1 each), the five picked ones are written and taken from it (-1 each), then Party_WriteBackAll again and sub_14031EEA8(55313, 30). Returns 1.

## State touched

- Calls: [Party_GetSlotStateSpecial](Party_GetSlotStateSpecial.md), [Party_WriteBackAll](Party_WriteBackAll.md), [Party_ReturnHandItems](Party_ReturnHandItems.md), [sub_1402875A4](sub_1402875A4.md), [Inventory_AddCount](Inventory_AddCount.md)
- Reads: [g_PartyUnits](../globals/g_PartyUnits.md)
- Writes: [g_PartyUnits](../globals/g_PartyUnits.md), [g_InventoryCounts](../globals/g_InventoryCounts.md)

## Referenced by

- Called by: [PartyMenu_EquipAbilityWord](PartyMenu_EquipAbilityWord.md), [sub_140366ABC](sub_140366ABC.md), [sub_140366FE0](sub_140366FE0.md)
- Observed behaviours: [JobNinetyThreeIsTestedAcrossTheBattleCode](../behaviors/JobNinetyThreeIsTestedAcrossTheBattleCode.md)

## Notes

Was sub_14028916C (hand-written sheet replaced; it named two callees the current body does not call). Whole function read (298 bytes).

## Open questions

? what sub_14031EEA8(55313, 30) does (a message or a sound).
