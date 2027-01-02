# SceneObject_GetSelected

- **Address:** `0x1402607C0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void *SceneObject_GetSelected(void)`
- **Callers:** many: the turn steps, the turn panel, the camera and target steps, TurnList_Build
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the scene object of the selected unit.

## Behavior

- V: walks g_SceneObjectList for the node whose byte +8 equals dword_140CF873C (the selected scene unit).
- V: BattleAct_GetActorObject does the same with dword_140C6AD8C (the acting one); the two differ, for one, when a rider moves on its mount: at 0x14020AC92 a unit with +0x12C & 3 makes its partner (scene unit +0x140) the actor.

## Referenced by

- Called by: [BattleTarget_AnswerStep](BattleTarget_AnswerStep.md), [BattleTarget_AskAnchor](BattleTarget_AskAnchor.md), [BattleTarget_Begin](BattleTarget_Begin.md), [BattleTarget_Open](BattleTarget_Open.md), [BattleTurn_ReturnToMenu](BattleTurn_ReturnToMenu.md), [Battle_StateConfirmAction](Battle_StateConfirmAction.md), [sub_14020327C](sub_14020327C.md)

## Notes

Was sub_1402607C0.

## Open questions

None recorded.
