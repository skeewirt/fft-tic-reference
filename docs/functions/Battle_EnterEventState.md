# Battle_EnterEventState

- **Address:** `0x1402024A8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Battle_EnterEventState(int mode)`
- **Callers:** BattleTurn_EventCheck, BattleTurn_EndEventCheck, sub_140210AF0 (right after BattleMsg_Dispatch kind 8 mode 0 started an event)
- **Callees:** sub_14021060C, sub_140273270, sub_140236300, sub_14023A7AC, EventControl_Reset

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the battle into its event state after an event script was started: battle state 52, the event camera block reset, and the event pause overlay object created when there is none.

## Behavior

- V: stores the mode in the high dword of xmmword_142FF9E38, sets g_BattleState = 52, calls sub_14021060C, sub_140273270 and sub_140236300; when task 2's block (qword 274 of the task table) is idle it resets the camera block (sub_14023A7AC and the copies from 0x140784480).
- V: clears dword_1407829D0, dword_140D3A864 and sets dword_140C6AD8C and dword_140CF873C to 255.
- V: when g_EventControl is null it allocates 64 bytes through the allocator at qword_140C696D0 + 32 (+344), installs the EventControl vtable, runs EventControl_Reset and stores it in g_EventControl.
- V (seen live 2026-12-07): an event started mid-battle without this call faulted in EventScript_LoadCurrent, which writes byte +52 of g_EventControl (null in a battle loaded from a save with no event run since); with it the event ran.

## State touched

- Calls: [EventControl_Reset](EventControl_Reset.md)
- Writes: [g_BattleState](../globals/g_BattleState.md), [g_EventControl](../globals/g_EventControl.md)

## Referenced by

- Appears in flows: [BattleEventStartFlow](../flows/BattleEventStartFlow.md)
- Called by: [BattleTurn_EndEventCheck](BattleTurn_EndEventCheck.md), [BattleTurn_EventCheck](BattleTurn_EventCheck.md), [Battle_CheckEventsForNoUnit](Battle_CheckEventsForNoUnit.md)

## Open questions

None recorded.
