# Party_SetSlotItem

- **Address:** `0x140288590`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int64_t Party_SetSlotItem(uint16_t unit, uint16_t kind, int16_t item)`
- **Callers:** CombatSet_FreeItems, sub_1402D7280, sub_1402D746C, sub_1402C20F0, sub_140336444, sub_14036C2A8, Party_DismissSelected
- **Callees:** sub_140288788, Inventory_AddCount, Hands_IsTwoHandGrip, Party_WriteBackAll

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts an item into one of a party unit's five equipment words (0 takes the item off): the old item goes back to the inventory, the hands are kept in the game's order.

## Behavior

- V: the item is masked to 0x3FF before the check and the store; sub_140288788(unit, kind, item) decides, and a negative answer leaves everything as it was (the function returns that answer).
- V: when the menu record byte +375 (the combat set worn) is not 0xFF and the word changes, +375 = 0xFF.
- V: Inventory_AddCount(old word, +1), except for unit 54 (the menus' scratch record); for a hand (kind 0 / 1) whose check answered other than 1, the other hand's word goes back to the inventory too and is cleared.
- V: then the word = the item; for a hand, when Hands_IsTwoHandGrip(+84, byte +366 & 2) answers 1 and the left hand word is set, the two hand words are swapped (the right hand keeps the gripped weapon).
- V: Party_WriteBackAll unless the unit is 54; returns 1.

## State touched

- Calls: [sub_140288788](sub_140288788.md), [Inventory_AddCount](Inventory_AddCount.md), [Hands_IsTwoHandGrip](Hands_IsTwoHandGrip.md), [Party_WriteBackAll](Party_WriteBackAll.md)

## Referenced by

- Called by: [CombatSet_FreeItems](CombatSet_FreeItems.md), [Party_DismissSelected](Party_DismissSelected.md)
- Observed behaviours: [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md)

## Notes

Was sub_140288590 (hand-written sheet replaced). Read whole in IDA (2026-12-12).

## Open questions

? what each answer of sub_140288788 means beyond negative = refused (1 keeps the other hand).
