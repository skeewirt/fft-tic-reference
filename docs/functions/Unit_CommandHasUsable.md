# Unit_CommandHasUsable

- **Address:** `0x14030E174`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_CommandHasUsable(unsigned int slot, uint8_t set, uint8_t kind, void *unit)`
- **Callers:** Unit_ListBattleCommands
- **Callees:** Unit_ListLearnedSetAbilities, Unit_ListItemCommandItems, Unit_ListThrowableItems, sub_14030E94C, Unit_ListArithmeticksSpells, Unit_GetGeomancyAbility, Unit_ListIaidoItems, Unit_ListAimAbilities

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether a command has anything the unit can use now: non-zero when it has, 0 when it has nothing (Unit_ListBattleCommands greys the row on 0).

## Behavior

- V: when the unit's byte +0x63 has 0x02 (Toad, read at 0x141853D43 = g_BattleUnitTable + 0x63, indexed by the slot shifted left by 9), only the kinds 0, 5, 6 and 8 go on (the mask 0x161 over kinds 0..8); every other kind answers 0.
- V: kind 0 (a list of abilities) answers the count Unit_ListLearnedSetAbilities lists for the set; kind 1 Unit_ListItemCommandItems, 2 Unit_ListThrowableItems, 4 Unit_GetGeomancyAbility (the ability of the unit's tile), 7 Unit_ListIaidoItems, 10 Unit_ListAimAbilities.
- V: kind 3 (Arithmeticks) answers non-zero only when sub_14030E94C lists something with the mask 0xF0, then with 0x0F, and Unit_ListArithmeticksSpells lists spells; the last count is the answer.
- V: any other kind below 15 answers 1 (nothing to list: always usable); kind 15 and above answers 0.
- V: the lists are built into its own stack (a 72-word ability list and byte lists beside it) and thrown away: only the count is kept.

## State touched

- Calls: [Unit_ListLearnedSetAbilities](Unit_ListLearnedSetAbilities.md), [Unit_ListItemCommandItems](Unit_ListItemCommandItems.md), [Unit_ListThrowableItems](Unit_ListThrowableItems.md), [sub_14030E94C](sub_14030E94C.md), [Unit_ListArithmeticksSpells](Unit_ListArithmeticksSpells.md), [Unit_GetGeomancyAbility](Unit_GetGeomancyAbility.md), [Unit_ListIaidoItems](Unit_ListIaidoItems.md), [Unit_ListAimAbilities](Unit_ListAimAbilities.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

## Referenced by

- Called by: [Unit_ListBattleCommands](Unit_ListBattleCommands.md)
- Observed behaviours: [BattleAbilityListBuffersHold20Words](../behaviors/BattleAbilityListBuffersHold20Words.md)

## Notes

Name is ours (was sub_14030E174; its hand-written sheet is merged here, which had the answer the wrong way round: 0 is the greyed case).

## Open questions

None recorded.
