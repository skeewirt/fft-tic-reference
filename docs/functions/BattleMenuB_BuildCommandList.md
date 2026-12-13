# BattleMenuB_BuildCommandList

- **Address:** `0x1402EA58C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BattleMenuB_BuildCommandList(int mode)`
- **Callers:** BattleCommand_BuildMenu
- **Callees:** Unit_ListLearnedSetAbilities, Unit_ListItemCommandItems, Unit_ListThrowableItems, sub_14030E94C, Unit_ListArithmeticksSpells, sub_14030EC48, Unit_ListIaidoItems, Unit_ListAimAbilities

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The twin of BattleMenu_BuildCommandList over the other family's globals.

## Behavior

- V: the same instructions as BattleMenu_BuildCommandList with its own globals: the unit word dword_140815200, the menu block g_BattleMenuListBlockB (0x14078DD40), the panel qword_14184B230, the command bytes g_BattleCommandBytesB, the set copy byte_14377D45D, the list kind table word_1408E64B2, the flag words g_BattleMenuListFlagsB, the row records at 0x14184B3C8 + 0x800 x dword_14184B22C (a shift by 11). It shares g_ListAlias, g_BattleCommandKinds and the list functions.
- V (traced 2026-12-06): in an Enhanced battle only BattleMenu_BuildCommandList ran.
- V: the per-entry greying ends at 0x1402EAC3E (twin of 0x140236E3E): r11 walks the flag words, the entry's cell is at the same index of the list object.

## State touched

- Calls: [Unit_ListLearnedSetAbilities](Unit_ListLearnedSetAbilities.md), [Unit_ListItemCommandItems](Unit_ListItemCommandItems.md), [Unit_ListThrowableItems](Unit_ListThrowableItems.md), [sub_14030E94C](sub_14030E94C.md), [Unit_ListArithmeticksSpells](Unit_ListArithmeticksSpells.md), [sub_14030EC48](sub_14030EC48.md), [Unit_ListIaidoItems](Unit_ListIaidoItems.md), [Unit_ListAimAbilities](Unit_ListAimAbilities.md)
- Reads: [g_InventoryCounts](../globals/g_InventoryCounts.md)

## Referenced by

- Called by: [BattleCommand_BuildMenu](BattleCommand_BuildMenu.md)
- Observed behaviours: [BattleAbilityListBuffersHold20Words](../behaviors/BattleAbilityListBuffersHold20Words.md)

## Notes

Name is ours (was sub_1402EA58C).

## Open questions

? which mode of the game runs this family (Classic is the likely one).
