# HalfOfMpHalvesInSixPlaces

- **Kind:** observed behaviour
- **Scope:** engine (support Half of MP, unit +0x99 bit 0x80)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleAct_CheckUseAndPayMp](../functions/BattleAct_CheckUseAndPayMp.md), [sub_14030B1A0](../functions/sub_14030B1A0.md), [Unit_ListLearnedSetAbilities](../functions/Unit_ListLearnedSetAbilities.md), [Ai_ListUnitCommands](../functions/Ai_ListUnitCommands.md), [BattleCommand_BuildScreen](../functions/BattleCommand_BuildScreen.md), [sub_14022F868](../functions/sub_14022F868.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Half of MP halves an action's MP cost (rounded down). Six routines each halve it themselves: the cost paid, its preview, the command lists, the AI's list and the two command menu builders.

## Behavior

- V: the cost is byte +0x0D of the action record (AbilityAction_GetRecord); the test is the unit's +0x99 compared signed with 0 (bit 0x80 set = below).
- V: BattleAct_CheckUseAndPayMp (0x1402829B9) and its preview twin sub_14030B1A0 (0x14030B262) halve it with shr ax, 1 before storing g_AbilityMpCost; Unit_ListLearnedSetAbilities (0x14030E508) and Ai_ListUnitCommands (0x140316F55) compute the half and keep the full cost by cmovge when the bit is clear.
- V: BattleCommand_BuildScreen (0x1402E65DD) and sub_14022F868 (0x14022FE93) halve the cost dx the command menu shows (shr dx, 1) and compare it with the unit's MP (+0x34) to grey the row.
- V (seen live 2026-12-07, Ramza with the bit set in memory): the White Magicks list showed Cure 3 and Curaja 10 (6 and 20 in the action records).
- V (tested live 2026-12-07): with the menu's halving forced to a quarter in memory the list showed 1 and 5, and Cure took 1 MP (200 -> 199); with the menu's cost forced to 0 the list showed the record's cost (6, 20) instead of 0.

## Open questions

? where the list falls back to the record's cost when the computed cost is 0.
