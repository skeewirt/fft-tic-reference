# BattleMenu_RunCommandPicker

- **Address:** `0x140236F14`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long BattleMenu_RunCommandPicker(void)`
- **Callers:** none direct; reached through data references (BattleMsg_UnitTurnScene and the task tables)
- **Callees:** BattleMenu_ConfirmRow, SceneTask_Terminate, sub_140101CC8, sub_1402030E0, sub_14022F868, sub_140233B24, BattleMenu_ClearCommandList, BattleMenu_BuildCommandList, sub_140239668

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the follow-up screens of the confirmed command row: it opens the command's list screen through BattleMenu_ConfirmRow, waits for the choice, remembers the cursor row per unit and repeats for the nested list levels.

## Behavior

- V: the command kind is byte g_BattleCommandKinds[cursor] and the gate byte_14184A9A0[cursor], the cursor being the word at +0x1B0 of the menu block qword_140D40950; both go to BattleMenu_ConfirmRow(kind, level, gate).
- V: the cursor memory is tbl_UiUnitMenuMemory, 17 bytes per unit; kind 3 uses a separate pair of bytes per level.
- V: it loops over the level (2, 1, 0, or 0 only when byte_142FD1597 is set), starts the list task BattleMenu_BuildCommandList each pass, ends with SceneTask_Terminate; for kind 12 it clears the cursor and calls sub_140233B24 first.
- I: the three levels are nested pickers (a command, its list, a sub-list); rests on the 2 -> 0 countdown and the three palette words written per level.

## State touched

- Calls: [BattleMenu_ConfirmRow](BattleMenu_ConfirmRow.md), [SceneTask_Terminate](SceneTask_Terminate.md), [sub_14022F868](sub_14022F868.md), [BattleMenu_ClearCommandList](BattleMenu_ClearCommandList.md), [BattleMenu_BuildCommandList](BattleMenu_BuildCommandList.md)

## Notes

This is the function IDA still calls __ld12mul_0 (a wrong label). It is the one caller of BattleMenu_ConfirmRow. Name is ours.

## Open questions

? what each level of the loop is on screen.
