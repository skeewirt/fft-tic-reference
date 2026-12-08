# BattleTurn_EndEventCheck

- **Address:** `0x140204B78`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 BattleTurn_EndEventCheck(void)`
- **Callers:** sub_14020A7F0, sub_140210AF0
- **Callees:** BattleMsg_Dispatch, Battle_EnterEventState, BTurn_StatusFlags, Battle_CommandTask, sub_1401EB530, sub_1402607C0, sub_1401FF6EC, sub_1403107A4, sub_14021060C, sub_1401FA79C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The battle's event check at the end of a unit's turn: probes the battle's end check and starts the event it parks, else lets the battle go on to the next turn.

## Behavior

- V: clears dword_140D3A85C, calls sub_1401EB530(g_BattleControl, 0), gets the turn object (sub_1402607C0) and probes BattleMsg_Dispatch(8, 2, unit, 0, 1, ...) for its unit (byte +444 of the record at +328).
- V: when the probe returns 2 and the parked event's map word (g_BattleMapWords[g_BattleParkedEvent] & 0xF300) is set, or GlobalWork byte +108 is set (what a trigger row's opcode 28 sets): keeps g_BattleState in dword_140D3A854, calls BattleMsg_Dispatch(8, 0, unit, 0, 1, 0), which starts the event, clears the high dword of xmmword_142FF9E38 and returns Battle_EnterEventState(0).
- V: otherwise, unless the probe returned 3: when BTurn_StatusFlags(unit record) has a bit of 0xF set it runs Battle_CommandTask; else g_BattleState = 20, sub_1401FF6EC(0, sub_1403107A4(unit)) and BattleMsg_Dispatch(3, 0, unit, 0, turn byte +340 bit 3, 0). Then sub_1401FA79C when turn byte +340 bit 3 is set, else dword_1407829D0 = 0 and sub_14021060C.
- V (seen live 2026-12-08, the trace above): its probe came once at the end of every turn, the player's and the enemies' alike, with the turn's unit.

## State touched

- Calls: [BattleMsg_Dispatch](BattleMsg_Dispatch.md), [Battle_EnterEventState](Battle_EnterEventState.md), [BTurn_StatusFlags](BTurn_StatusFlags.md), [Battle_CommandTask](Battle_CommandTask.md)
- Reads: [g_BattleMapWords](../globals/g_BattleMapWords.md), [g_BattleParkedEvent](../globals/g_BattleParkedEvent.md)

## Referenced by

- Called by: [sub_14020A7F0](sub_14020A7F0.md)
- Observed behaviours: [BattleEventChecksPerTurn](../behaviors/BattleEventChecksPerTurn.md)

## Notes

Was named sub_140204B78; its old sheet described it as a command page, which it is not. The parked event starts here whatever its map word when GlobalWork +108 is set, unlike BattleTurn_EventCheck, which tests the map word only.

## Open questions

? what sub_1401EB530 and sub_14021060C do at a turn's end.
