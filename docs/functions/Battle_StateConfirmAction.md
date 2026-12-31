# Battle_StateConfirmAction

- **Address:** `0x14020C30C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `double Battle_StateConfirmAction(void)`
- **Callers:** sub_140210AF0
- **Callees:** SceneObject_GetSelected, BattleDialog_IsOpen, BattleDialog_Show, Input_TestAction, GlobalWork_GetFastForwardMode, GlobalWork_GetSpeedMultiplier, Battle_StateFrameCommon

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Battle state 25: the action's preview is open and waits for the answer.

## Behavior

- V: for a unit whose scene object has bit 0x08 of +340: confirm (action 0x1A) goes on with the action, back (0x1B) leaves the preview. With the battle's dialog open its answer decides: 0 goes on, 1 or 100 leaves.
- V: for every other unit the preview stays 180 frames, fewer in fast-forward (180 through the speed, at least 30), and confirm ends it.
- V: while the state lasts byte +66232 of the battle screen is 1.

## State touched

- Calls: [SceneObject_GetSelected](SceneObject_GetSelected.md), [BattleDialog_IsOpen](BattleDialog_IsOpen.md), [BattleDialog_Show](BattleDialog_Show.md), [Input_TestAction](Input_TestAction.md), [GlobalWork_GetFastForwardMode](GlobalWork_GetFastForwardMode.md), [GlobalWork_GetSpeedMultiplier](GlobalWork_GetSpeedMultiplier.md), [Battle_StateFrameCommon](Battle_StateFrameCommon.md)

## Notes

Was sub_14020C30C.

## Open questions

? what byte +66232 changes on the screen.
