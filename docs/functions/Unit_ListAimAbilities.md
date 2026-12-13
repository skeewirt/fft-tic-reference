# Unit_ListAimAbilities

- **Address:** `0x14030EFE4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_ListAimAbilities(int unit_slot, uint8_t command, uint16_t *words, uint8_t *bytes_a, uint8_t *bytes_b)`
- **Callers:** BattleMenu_BuildCommandList, BattleMenuB_BuildCommandList, Unit_CommandHasUsable
- **Callees:** Unit_ListLearnedSetAbilities

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The list of the charge command (command kind 10, Aim): the usable-ability list into the caller's word list and two of its byte lists.

## Behavior

- V: it calls Unit_ListLearnedSetAbilities(unit, command, words, scratch, bytes_a, -, scratch, bytes_b) and returns its count: the other two side lists are 16-byte locals of its own 0x78 frame (the second against the stack cookie); the sixth argument is not set (Unit_ListLearnedSetAbilities does not read it).
- V: the battle menu builders pass the list object's word list and its byte lists at +492 and +738; Unit_CommandHasUsable a 72-word list and two 24-byte lists.
- V (seen live): Aim's eight abilities 406..413 were listed with the charge bytes 3, 4, 5, 6, 7, 8, 10 and 13 in bytes_a; Unit_CommandHasUsable(unit, 8, 10) returned 8.

## State touched

- Calls: [Unit_ListLearnedSetAbilities](Unit_ListLearnedSetAbilities.md)

## Referenced by

- Called by: [BattleMenuB_BuildCommandList](BattleMenuB_BuildCommandList.md), [BattleMenu_BuildCommandList](BattleMenu_BuildCommandList.md), [Unit_CommandHasUsable](Unit_CommandHasUsable.md)

## Notes

Name is ours (was sub_14030EFE4). Command kind 10 is set 8 (Aim) in g_CommandKind.

## Open questions

None recorded.
