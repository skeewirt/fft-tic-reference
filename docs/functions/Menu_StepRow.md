# Menu_StepRow

- **Address:** `0x1400E5E0C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Menu_StepRow(void *bridge, void *menu, int row, int delta, char wrap)`
- **Callers:** Menu_StepRowFromInput, sub_14022BD58, sub_1402E28E4, sub_1402E29C4
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves a battle menu's cursor row by delta and tells the Enhanced screen: the new row comes back.

## Behavior

- V (read 2026-12-19): the new row is row + delta; with wrap it goes past the last row (the menu record's word +30) to 0 and below 0 to the last row, without wrap it stops at 0 and at the last row. A delta of 0 keeps the row.
- V: the bridge (g_CharaRenderMgr) holds the menus' records at +6256 (up to 156); when the menu is one of them, a row the screen itself picked (sub_1400E62B0, the pointer) wins over the computed one, and a changed row is handed to the screen (sub_1400E5D84).
- V: for the battle Abilities menu the record is g_BattleMenuBlock +352 (its last row, the command count less 1, at +382, written by BattleMenu_BuildAbilityCommands); seen live 2026-12-19: one read of +382 here per DOWN press.

## Referenced by

- Called by: [Menu_StepRowFromInput](Menu_StepRowFromInput.md)

## Open questions

None recorded.
