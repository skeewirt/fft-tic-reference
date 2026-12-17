# BattleCameraGoesThroughTheEventsView

- **Kind:** observed behaviour
- **Scope:** engine (the camera at the start of a battle)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [EventView_ReadCamera](../functions/EventView_ReadCamera.md), [Camera_SetAngles](../functions/Camera_SetAngles.md), [EventScript_SkipTick](../functions/EventScript_SkipTick.md), [EventState_MoveTask](../functions/EventState_MoveTask.md), [Deployment_Start](../functions/Deployment_Start.md), [Deployment_Finish](../functions/Deployment_Finish.md), [BattleCamera_Reset](../functions/BattleCamera_Reset.md), [BattleCamera_SetPointAndAngles](../functions/BattleCamera_SetPointAndAngles.md), [0x19](../opcodes/README.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The camera of a battle's start belongs to its event: the event's view state is handed to the camera each frame, and read back from it while no event runs. A random battle has the same event on every map, so its first turn is always seen from the same side.

## Behavior

- V: event variables 26 to 28 are the point looked at, 29 the angle down, 30 the angle around (4096 a turn), 31 the roll, 32 the scale. EventScript_SkipTick gives the three angles to Camera_SetAngles each frame, from three words at 0x142FEF840.
- V: instruction 0x19 moves the seven to its operands in the number of frames it names; 10000 leaves a value as it is.
- V: the angle around says where the camera stands: 0x200 where x is high and y low, 0x600 both high, 0xA00 x low and y high, 0xE00 both low.
- V (seen live 2026-12-17): a battle loads at 0xE00 (BattleCamera_Reset), deployment keeps that, Deployment_Finish sets 302 and 0xE00 again, and the battle's event then runs its own pan. Event 401, which starts every battle without trigger rows of its own (BattleMsg_Dispatch, kind 8), goes 0x200, 0xA00, 0xE00 and leaves the camera there for the first turn.

## Open questions

None recorded.
