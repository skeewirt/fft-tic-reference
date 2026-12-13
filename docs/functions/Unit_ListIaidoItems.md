# Unit_ListIaidoItems

- **Address:** `0x14030EEF0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_ListIaidoItems(int unit_slot, uint8_t command, uint8_t *out)`
- **Callers:** BattleMenu_BuildCommandList, BattleMenuB_BuildCommandList, Unit_CommandHasUsable
- **Callees:** sub_14030DB88, Unit_ListLearnedSetAbilities, qsort

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The item list of the Iaido command: each usable Iaido ability as the katana item it draws, sorted by the game's item order.

## Behavior

- V: it returns 0 when sub_14030DB88 finds no live unit; for a command other than 19, or an empty usable list, it writes the terminator 0xFF and returns 0.
- V: Unit_ListLearnedSetAbilities(unit, 19, ...) builds the usable list into a 16-word stack list (rsp + 0x80) and four 16-byte side lists.
- V: each word up to 0x16F becomes the byte (word - 0x26) (ability 76 gives item 38); the bytes are sorted with qsort and Item_CompareSortOrder, 0xFF ends the list, and it returns 0x100 + the count.
- V (seen live): the ten Iaido abilities 76..85 listed items 0x26..0x2F with their held counts; Unit_CommandHasUsable(unit, 19, 7) returned 0x10A.

## State touched

- Calls: [sub_14030DB88](sub_14030DB88.md), [Unit_ListLearnedSetAbilities](Unit_ListLearnedSetAbilities.md)

## Referenced by

- Called by: [BattleMenuB_BuildCommandList](BattleMenuB_BuildCommandList.md), [BattleMenu_BuildCommandList](BattleMenu_BuildCommandList.md), [Unit_CommandHasUsable](Unit_CommandHasUsable.md)

## Notes

Name is ours (was sub_14030EEF0). The 0x100 in the result tags an item list, as Unit_ListItemCommandItems does. Item_CompareSortOrder is handed to qsort as the comparator, not called here.

## Open questions

None recorded.
