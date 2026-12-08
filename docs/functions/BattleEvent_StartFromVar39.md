# BattleEvent_StartFromVar39

- **Address:** `0x140236378`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void *BattleEvent_StartFromVar39(void)`
- **Callers:** BattleMsg_Dispatch (kind 8, mode 0, at its event starts: trigger row fired, scene variable 509 events, the defeat event)
- **Callees:** sub_140236300, sub_14023A7AC, SceneVar_Read, sub_1402F4618, SceneTask_Start, UIState_EndTransition

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the event script whose number is in scene variable 39 as task 1 of the second task table, from inside a running battle.

## Behavior

- V: calls sub_140236300, sets word_140D408F4 = 1; when scene variable 509 is set, resets the camera block (sub_14023A7AC and copies from 0x140784480) and clears word_140D4090C and dword_142FEC520.
- V: clears g_EventViewerChained; when scene variable 39 is non-zero, clears word_140D4090C and dword_142FEC520, calls sub_1402F4618(2, 0, 0, 0) and SceneTask_Start(1, EventScript_TaskMain).
- V: ends with UIState_EndTransition(g_UIStateFade, 0).
- V (seen live 2026-12-07): called on the game thread with scene variable 39 = 43 during a random battle (after BattleAction_StartScript(0, 255, 255) and word_140D4080C = 1, as BattleMsg_Dispatch kind 8 does), event 43 was loaded and ran: its balloons played over the battle map once the command menu task had ended.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [SceneTask_Start](SceneTask_Start.md), [UIState_EndTransition](UIState_EndTransition.md)

## Referenced by

- Appears in flows: [BattleEventStartFlow](../flows/BattleEventStartFlow.md)

## Notes

The event number is never passed: it is whatever scene variable 39 holds when EventScript_LoadCurrent runs.

## Open questions

? what sub_140236300 and sub_1402F4618(2, 0, 0, 0) prepare.
