# BattleTurn_EventCheck

- **Address:** `0x14020261C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 BattleTurn_EventCheck(__int64 turn)`
- **Callers:** Battle_CommandTask, sub_140202864, sub_140206C90
- **Callees:** BattleMsg_Dispatch, Battle_EnterEventState, SceneVar_Read, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, BTurn_MarkActionDone

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One of the battle's event checks during a unit's turn (the battle's end check, BattleMsg_Dispatch kind 8, for the unit of the turn object): at the turn's start and after each move or action; when the check starts an event it puts the battle in its event state.

## Behavior

- V: the unit is byte +444 of the record at turn +328. With g_BattleTurnResult 256 or 65280 it calls BattleMsg_Dispatch(8, 0, unit, 0, 1, 0): mode 0, which runs the battle's trigger rows and starts the event a row fires.
- V: with g_BattleTurnResult 512 or 768 it first probes (mode 2). When the probe returns 2 and the parked event's map word (g_BattleMapWords[g_BattleParkedEvent] & 0xF300) is set, it calls mode 0 when byte +10 of the turn object is 4 or more, else mode 1; when the probe returns anything else, or the map word is 0, it calls mode 1 (which runs nothing). Any other g_BattleTurnResult: mode 1.
- V: when the last call returns 2 (an event started): clears the high dword of xmmword_142FF9E38, keeps g_BattleState in dword_140D3A854, calls Battle_EnterEventState(0), then reads the EventId row of scene variable 39 (nxd table 156): when its byte +37 (ends_action) is set and the unit's moved bit (+441 bit 0) is set, it sets byte +339 bit 4 of the turn object and calls BTurn_MarkActionDone(unit). Returns 1; also 1 when the call returned 3; else 0.
- V (seen live 2026-12-08, a trace of every kind-8 call with its return address over several turns of a random battle): its mode-0 calls came twice at each unit's turn start and once after each move and each action that did not end the turn; its probe-then-mode-1 pair came twice, both for the same unit: once right after its end probe, once right before the mode-0 checks of its next turn start. g_BattleTurnResult read 256 at the turn's start and still 256 at the check after a move.

## State touched

- Calls: [BattleMsg_Dispatch](BattleMsg_Dispatch.md), [Battle_EnterEventState](Battle_EnterEventState.md), [SceneVar_Read](SceneVar_Read.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [BTurn_MarkActionDone](BTurn_MarkActionDone.md)
- Reads: [g_BattleTurnResult](../globals/g_BattleTurnResult.md), [g_BattleMapWords](../globals/g_BattleMapWords.md), [g_BattleParkedEvent](../globals/g_BattleParkedEvent.md), [g_BattleState](../globals/g_BattleState.md)

## Referenced by

- Called by: [BattleTurn_ReturnToMenu](BattleTurn_ReturnToMenu.md), [Battle_CommandTask](Battle_CommandTask.md)
- Observed behaviours: [BattleEventChecksPerTurn](../behaviors/BattleEventChecksPerTurn.md), [EventIdRowOfTheCurrentEventIsReadWithoutANullTestWhenSkipping](../behaviors/EventIdRowOfTheCurrentEventIsReadWithoutANullTestWhenSkipping.md)

## Notes

Was named sub_14020261C; its old sheet described it as a map message, which it is not.

## Open questions

? what g_BattleTurnResult 65280 and 768 stand for; ? what byte +10 of the turn object counts.
