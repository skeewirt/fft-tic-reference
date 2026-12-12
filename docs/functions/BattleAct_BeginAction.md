# BattleAct_BeginAction

- **Address:** `0x14028198C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleAct_BeginAction(int unit)`
- **Callers:** sub_140206344; Ai_SimulateActionOnTargets.
- **Callees:** BattleAct_CheckUseAndPayMp, BattlePreview_BuildAction, Battle_StoreActionForMimics, sub_1402829FC.

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the action a battle unit has chosen: checks that it can be used (and its MP), builds the action and makes the battle's copy of it. The real action path and the AI's simulation of an action both call it.

## Behavior

- V: sets g_BattleStateGate to 0 and g_BattleActorSlot to -1 first; returns -1 when the unit is 21 or more or its record byte +1 is 0xFF.
- V: when dword_14186AFF8 is non-zero it calls sub_1402829FC(record) and returns 6.
- V: otherwise it calls BattleAct_CheckUseAndPayMp(record); a non-zero result goes to sub_1402829FC(record) and is returned.
- V: on 0: word_14186AF5C = the record word +418, g_BattleActorSlot = the unit, the word +462 and the byte +443 of all 21 records are cleared, then BattlePreview_BuildAction(record) and Battle_StoreActionForMimics(record) run; returns 0.
- I: since Ai_SimulateActionOnTargets calls it too, the battle's copy of the action (Battle_StoreActionForMimics) is also written for actions the AI only simulates; the end of a real action is BattleAct_EndStep.

## State touched

- Calls: [BattleAct_CheckUseAndPayMp](BattleAct_CheckUseAndPayMp.md), [BattlePreview_BuildAction](BattlePreview_BuildAction.md), [Battle_StoreActionForMimics](Battle_StoreActionForMimics.md)

## Referenced by

- Called by: [Ai_SimulateActionOnTargets](Ai_SimulateActionOnTargets.md)

## Notes

The name is ours (IDB: sub_14028198C).

## Open questions

? what dword_14186AFF8 marks; ? what sub_1402829FC undoes.
