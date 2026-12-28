# BattleTarget_PickTileStep

- **Address:** `0x14020C7F8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleTarget_PickTileStep(__int64 a1, __int64 a2, __int64 a3)`
- **Callers:** sub_140210AF0
- **Callees:** BattleMap_GetTileRecord, Input_TestAction, Announce_RaiseWithBattleArgs, SceneObject_FindByUnitIndex, Battle_StateFrameCommon, SceneTask_WaitFrame, sub_140202864 and the other step helpers

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Battle state 23: the player moves the cursor and picks the tile an action is aimed at.

## Behavior

- V: on confirm it tests bit 0x40 of byte 5 of the tile record under the cursor (BattleMap_GetTileRecord), the bit the range builders set; without it the battle goes to state 24 with message 0x3EB (that tile cannot be targeted).
- V: cancel leaves the state.

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Input_TestAction](Input_TestAction.md), [Announce_RaiseWithBattleArgs](Announce_RaiseWithBattleArgs.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [Battle_StateFrameCommon](Battle_StateFrameCommon.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md)

## Notes

Was sub_14020C7F8.

## Open questions

? the meaning of its three arguments.
