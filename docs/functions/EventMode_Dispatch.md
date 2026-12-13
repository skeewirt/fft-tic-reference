# EventMode_Dispatch

- **Address:** `0x1402CB9E8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventMode_Dispatch(void)`
- **Callers:** EventMode_DispatchTask (a tail jump)
- **Callees:** BattleStart_ObjectiveTask, SceneTask_FindFree, SceneTask_Start, SceneVar_Read, sub_140326180, sub_1402C5290, sub_1402F7F4C, Battle_InitScene, SceneTask_Terminate

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the helper task an event opcode 0x78 asks for, by its mode (operand 1) and argument (operand 2).

## Behavior

- V: the mode and argument are the task block's first and third dwords (off_140783088, block of dword_140D40948).
- V: mode 8 and above: BattleStart_ObjectiveTask(argument) and nothing else; 0: task sub_1402CB054 (sub_1402C5290 with the argument); 1: sub_1402C7DAC; 2: sub_1402C53F0, and when bit 3 of dword_1437ADF48 is set it first reads scene variable 508 and the battle number (dword_1437EDF50: 543..547 call sub_140326180(42), 570..571 sub_140326180(30)); 3 and 4: nothing; 5: sub_1402C6514; 6: sub_1402C72B8; 7: Battle_InitScene, unless g_EventSkipFlags' low dword is 1 (an event replayed from the event viewer).
- V (seen live 2026-12-05): event 401 (battle start) ran modes 8 and 0; a random battle's end event ran modes 2, 3, 4, 5, 6 and 7.

## State touched

- Calls: [BattleStart_ObjectiveTask](BattleStart_ObjectiveTask.md), [SceneTask_FindFree](SceneTask_FindFree.md), [SceneTask_Start](SceneTask_Start.md), [SceneVar_Read](SceneVar_Read.md), [Battle_InitScene](Battle_InitScene.md), [SceneTask_Terminate](SceneTask_Terminate.md)

## Referenced by

- Observed behaviours: [GuestRecordsHoldOnlyStoryCharacters](../behaviors/GuestRecordsHoldOnlyStoryCharacters.md)

## Notes

Name is ours (was sub_1402CB9E8). Counts of each mode in the stock scripts: the 0x78 opcode record.

## Open questions

? what the tasks of modes 0, 1, 2, 5 and 6 show.
