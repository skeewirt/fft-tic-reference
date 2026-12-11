# BattleEventStartFlow

- **Kind:** flow
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the battle runs an event script in the middle of a fight. After a unit's action the battle's end check (BattleMsg_Dispatch kind 8) first probes the trigger rows in mode 2: a fired row parks the event number and restores scene variable 39. The caller then tests the parked event's map word and, when it allows, calls kind 8 again in mode 0, which starts the script as task 1. The script itself waits for the command menu and the other battle tasks to end before its first instruction runs.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 probe"></a>1 probe | [BattleMsg_Dispatch](../functions/BattleMsg_Dispatch.md) | V | Kind 8, mode 2 (the callers BattleTurn_EventCheck, BattleTurn_EndEventCheck and the battle frame update sub_140210AF0, the last only while g_BattleTurnResult is 0x200): while word_140D407CC is set, SceneTransition_CheckTables runs the trigger rows; when one fires, the value it left in scene variable 39 is copied to g_BattleParkedEvent, scene variable 39 gets its old value back, and the call returns 2. |
| <a id="2 gate"></a>2 gate | [g_BattleMapWords](../globals/g_BattleMapWords.md) | V | With 2 returned, the caller tests g_BattleMapWords[g_BattleParkedEvent] & 0xF300 (one word per event number). Only when it is non-zero does it call kind 8 again in mode 0 (BattleTurn_EventCheck with mode 1 instead when byte +10 of its object is below 4; BattleTurn_EndEventCheck also when GlobalWork +108 is set). |
| <a id="3 start"></a>3 start | [BattleAction_StartScript](../functions/BattleAction_StartScript.md) | V | Kind 8, mode 0: SceneTransition_CheckTables runs again (it writes scene variable 39), then BattleAction_StartScript(0, 255, 255), word_140D4080C = 1 and BattleEvent_StartFromVar39. |
| <a id="4 task"></a>4 task | [BattleEvent_StartFromVar39](../functions/BattleEvent_StartFromVar39.md) | V | With scene variable 39 non-zero: SceneTask_Start(1, EventScript_TaskMain). EventScript_LoadCurrent loads the script of that number when it differs from g_LoadedEventNumber. |
| <a id="4b state"></a>4b state | [Battle_EnterEventState](../functions/Battle_EnterEventState.md) | V | The caller then calls Battle_EnterEventState(0): battle state 52, and the EventControl object that EventScript_LoadCurrent writes to is created when missing. |
| <a id="5 wait"></a>5 wait | [EventScript_Run](../functions/EventScript_Run.md) | V | Before its first instruction the script waits for tasks 2 to 13 to end (SceneTask_WaitEnded), task 8 being the command menu (BattleCommand_MenuTaskEntry), then resets g_EventCharaDrawSlots. |
| <a id="6 actors"></a>6 actors | [EventRef_ResolveSlot](../functions/EventRef_ResolveSlot.md) | V | Each unit instruction resolves its reference: character numbers through the units of the battle, 100 to 103 through g_EventCharaDrawSlots, 104 / 105 by scans. A reference that matches nothing makes the instruction do nothing; the wait of opcode 0x29 (EventUnit_WaitIdle) returns at once for it. |

## Behavior

- V (seen live 2026-12-07): with scene variable 39 written to 43 and BattleAction_StartScript, word_140D4080C = 1 and BattleEvent_StartFromVar39 called on the game thread during Ramza's command menu, nothing changed until Wait was chosen; then event 43's dialogue (Wiegraf and Gustav's lines) played over the random battle's map. The stock scene's own actors (references 0x20, 0x82, 0x1B) were not drawn; its reference 1 resolved to Ramza and the script stopped for good on a wait for him (opcode 0x29).
- V: forcing only the probe (SceneTransition_CheckTables returning 1 with scene variable 39 = 43) parked event 43 but did not start it while its map word was 0; setting the word to 0x8000 was not enough either while the command menu task was alive.
- V (seen live 2026-12-07): a script assembled from event 43's fight with Wiegraf named 100 and Gustav 101, started the same way plus Battle_EnterEventState(0), with g_EventCharaDrawSlots set to Ramza's and an enemy's scene slots at a stop right after the reset, played the scene's pose frames and offset moves on those two units; nothing else wrote the table during the script. After End both units kept their last offset, and the enemy its last event pose.
- I: an event made to run in a battle must name its units by references the battle has: 100 to 103 filled after the script's start, or character numbers of units present.
- V: GlobalWork +108 is tested by BattleTurn_EndEventCheck only; BattleTurn_EventCheck and the battle frame update (sub_140210AF0) never read it. BattleTurn_EventCheck makes its mode-1 (or mode-0) call whatever its probe returned; sub_140210AF0 makes its mode-0 call only when the parked event's map word allows, and none otherwise.
- V (tested limit, seen live 2026-12-10): with GlobalWork +108 left set and no event started by the mode-0 call, BattleTurn_EndEventCheck still calls Battle_EnterEventState(0): the battle stayed in its event state with no script and the next turn never came (an enemy's turn); clearing the byte afterwards did not free it.
- V (seen live 2026-12-10, a charged White Magicks spell going off): the probe of BattleTurn_EventCheck (g_BattleTurnResult 0x200) and its mode-1 call ran for the caster; an event started by that mode-1 call took the place of the spell (no effect, no MP paid, no JP). After the spell's BattleAct_EndStep, no kind-8 mode-0 or mode-1 call came for the caster before the next unit's turn.

## Open questions

? which g_BattleTurnResult values the battle frame update's own probe (sub_140210AF0, while it is 0x200) meets in play.
