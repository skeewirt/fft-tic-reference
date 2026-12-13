# Unit_ListArithmeticksSpells

- **Address:** `0x14030EA38`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_ListArithmeticksSpells(int unit_slot, uint8_t command, int16_t *out)`
- **Callers:** BattleMenu_BuildCommandList, BattleMenuB_BuildCommandList, Unit_CommandHasUsable
- **Callees:** sub_14030DB88, Unit_ListLearnedSetAbilities, AbilityAction_GetRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The spells Arithmeticks can cast for a unit: every usable action with action-record flag 0x40 of four fixed skillsets.

## Behavior

- V: it returns 0 when sub_14030DB88 finds no live unit in the slot; for a command other than 21 it writes the terminator 0xFFFF and returns 0.
- V: the four skillsets are the immediate 0x100C0B0A stored at rsp + 0x40 (0x14030EA66) and read one byte at a time: 10 White Magicks, 11 Black Magicks, 12 Time Magicks, 16 Mystic Arts, in that order. The table at 0x140684E44 that the AI's two Arithmeticks pickers read holds the same four bytes: the rule exists twice.
- V: for each set Unit_ListLearnedSetAbilities(unit, set, ...) builds the usable list into a 20-word stack list (rsp + 0xA8) and four 24-byte side lists; every listed word whose AbilityAction_GetRecord(id) byte 5 has bit 0x40 is appended to out as a word.
- V: out ends with 0xFFFF; it returns the number of words written. There is no bound against out: the battle menu builders pass the list object's word list (80 entries), Unit_CommandHasUsable a 72-word stack list; four lists of at most 16 entries each fit both.
- V (seen live): with every White Mage spell learned, ids 1, 2, 3, 5, 6, 7, 8, 9, 11, 13, 14 and 15 were listed; the action records of Curaja (4), Protectja (10) and Shellja (12) hold 0x22 in byte 5 (no 0x40; Cura's holds 0xE2) and 0 in byte 6, so Unit_ListLearnedSetAbilities lists them and this filter drops them. Unit_CommandHasUsable(unit, 21, 3) returned 12 for the same unit.
- V (seen live 2026-12-07): a unit with every Summoner ability learned and set 13 among the sets got the game's notice 'Has not learned any abilities that can be used with Arithmeticks.': the summons' action records lack bit 0x40 of byte 5, so a set alone does not make its spells castable.

## State touched

- Calls: [sub_14030DB88](sub_14030DB88.md), [Unit_ListLearnedSetAbilities](Unit_ListLearnedSetAbilities.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md)

## Referenced by

- Called by: [BattleMenuB_BuildCommandList](BattleMenuB_BuildCommandList.md), [BattleMenu_BuildCommandList](BattleMenu_BuildCommandList.md), [Unit_CommandHasUsable](Unit_CommandHasUsable.md)

## Notes

Name is ours (was sub_14030EA38). Shown after the two Arithmeticks queries (target and trigger) are chosen.

## Open questions

None recorded.
