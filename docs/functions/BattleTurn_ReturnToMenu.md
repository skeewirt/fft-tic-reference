# BattleTurn_ReturnToMenu

- **Address:** `0x140202864`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleTurn_ReturnToMenu(void)`
- **Callers:** BattleTarget_PickTileStep, sub_14020A18C, sub_14020A7F0, sub_14020B270, sub_14020D7A8, sub_140210AF0
- **Callees:** BattleAct_GetActorObject, SceneObject_GetSelected, SceneUnit_SyncControlFlag, BattleTurn_EventCheck, BattleCamera_TurnForTile, sub_1401EB530, sub_1401FA79C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Leaves a sub-step of a turn: the view and the control go back to the acting unit.

## Behavior

- V: clears dword_140D3A85C, calls sub_1401EB530(g_BattleControl, 0), takes the actor's and the selected scene object, sub_1401FA79C, then SceneUnit_SyncControlFlag on the actor.
- V: when BattleTurn_EventCheck answers yes it sets dword_1407DC2BC to 1; else it clears dword_140D3A844, sets g_BattleState to 3 and turns the camera to the actor's tile (BattleCamera_TurnForTile).

## State touched

- Calls: [BattleAct_GetActorObject](BattleAct_GetActorObject.md), [SceneObject_GetSelected](SceneObject_GetSelected.md), [SceneUnit_SyncControlFlag](SceneUnit_SyncControlFlag.md), [BattleTurn_EventCheck](BattleTurn_EventCheck.md), [BattleCamera_TurnForTile](BattleCamera_TurnForTile.md)

## Referenced by

- Called by: [sub_14020A7F0](sub_14020A7F0.md)

## Notes

Was sub_140202864. I: the name (the callers are the steps a player backs out of).

## Open questions

None recorded.
