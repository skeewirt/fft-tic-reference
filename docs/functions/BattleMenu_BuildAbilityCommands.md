# BattleMenu_BuildAbilityCommands

- **Address:** `0x1402371F8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int16_t BattleMenu_BuildAbilityCommands(void)`
- **Callers:** BattleMsg_UnitTurnScene
- **Callees:** Unit_ListBattleCommands, Unit_GetActionGateState, sub_140226208, BattleCommandUi_SetEntry, SceneVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the Abilities menu of the acting unit: the command list, the menu rows and the entries of the Enhanced command screen.

## Behavior

- V: lists the acting unit's commands with Unit_ListBattleCommands into g_BattleCommandBytes; when the unit's action gate (Unit_GetActionGateState) is 2, every command but kind 13 is greyed.
- V: clears the screen's entries 0..3 (BattleCommandUi_SetEntry(i, 0, 0)), then for each listed command (up to 6) writes the row flags (word_140782FB8: 4099 greyed, 3 not), the name token 0xB000 + set into g_EventTextArgs and the battle message object, and BattleCommandUi_SetEntry(row, token, greyed ? 4 : 0).
- V: with scene variable 99 set and fewer than 6 rows it adds a row of set 0xBC (token 45244) that does not reach the screen's entries.
- V: sets the menu block's row count words (g_BattleMenuBlock +374, +366, +358 = 16 x (rows + 1)) and +382 = rows - 1; returns rows - 1.
- V (seen live 2026-12-09): with 5 commands the cursor stopped on all 5 rows and wrapped after the fifth; the fifth row was not drawn.

## State touched

- Calls: [Unit_ListBattleCommands](Unit_ListBattleCommands.md), [Unit_GetActionGateState](Unit_GetActionGateState.md), [sub_140226208](sub_140226208.md), [BattleCommandUi_SetEntry](BattleCommandUi_SetEntry.md), [SceneVar_Read](SceneVar_Read.md)
- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md), [g_BattleMsgObject](../globals/g_BattleMsgObject.md)

## Referenced by

- Called by: [BattleMsg_UnitTurnScene](BattleMsg_UnitTurnScene.md)

## Notes

Was sub_1402371F8 (its hand-written sheet merged here). That sheet named the caller sub_140237494 and guessed the builder could emit only three rows; the 2026-12-09 read gives BattleMsg_UnitTurnScene as the caller and up to 6 rows.

## Open questions

? what sub_140226208(20496) returns (the row records, 5 bytes each).
