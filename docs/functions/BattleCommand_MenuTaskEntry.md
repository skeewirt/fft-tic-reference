# BattleCommand_MenuTaskEntry

- **Address:** `0x140237914`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 BattleCommand_MenuTaskEntry(void)`
- **Callers:** the battle's command step (task start through a function pointer)
- **Callees:** sub_14022CBE4, SceneTask_Terminate

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The task entry of the battle command menu (task 8 of the second task table while a unit's command menu is up): runs the menu and ends the task when a command is chosen.

## Behavior

- V: takes the record of the current task (dword_140D40948); sets each word of its list (+40, count +30) that reads 1 or 60 to 1.
- V: marks its task block busy (qword_140D40AA8[256 x task] = 1), runs sub_14022CBE4 (the menu itself), stores the record's byte +80 into the menu memory row tbl_UiUnitMenuMemory[17 x dword_1407DCF98 high word], then SceneTask_Terminate.
- V (seen live 2026-12-07): task 8 ran this entry while Ramza's command menu was up; it ended when Wait was chosen.

## State touched

- Calls: [SceneTask_Terminate](SceneTask_Terminate.md)

## Open questions

None recorded.
