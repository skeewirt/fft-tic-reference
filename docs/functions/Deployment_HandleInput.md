# Deployment_HandleInput

- **Address:** `0x1401F22D0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Deployment_HandleInput(void *state)`
- **Callers:** Deployment_RunScreen
- **Callees:** Input_TestAction, SceneVar_Read, Announce_RaiseWithBattleArgs, SceneUnit_Release, SceneTask_WaitFrame, Deployment_CompactPlaced, Deployment_UpdateCarousel, DeploymentGrid_CommenceCheck, Deployment_MoveCursorToFreeCell, Deployment_ConfirmPlacement, Deployment_DropHeldUnit, Deployment_SelectTile, Deployment_SelectNextUnplaced

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The buttons of the deployment screen.

## Behavior

- V: action 0x1A confirms, 0xE7 picks up a placed unit, 0x1B removes or goes back, 0xD3 opens Status, 0x1F runs the commence check, 0xF2 goes to the other group (two areas only).
- V: with event variable 511 set, removing party record 0 only shows notice 116.
- V: removing a unit sets the bytes +1 and +0x1B5 of its record to 0xFF, waits four frames and takes it off the placed list.

## State touched

- Calls: [Input_TestAction](Input_TestAction.md), [SceneVar_Read](SceneVar_Read.md), [Announce_RaiseWithBattleArgs](Announce_RaiseWithBattleArgs.md), [SceneUnit_Release](SceneUnit_Release.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [Deployment_CompactPlaced](Deployment_CompactPlaced.md), [Deployment_UpdateCarousel](Deployment_UpdateCarousel.md), [DeploymentGrid_CommenceCheck](DeploymentGrid_CommenceCheck.md), [Deployment_MoveCursorToFreeCell](Deployment_MoveCursorToFreeCell.md), [Deployment_ConfirmPlacement](Deployment_ConfirmPlacement.md), [Deployment_DropHeldUnit](Deployment_DropHeldUnit.md), [Deployment_SelectTile](Deployment_SelectTile.md), [Deployment_SelectNextUnplaced](Deployment_SelectNextUnplaced.md)

## Referenced by

- Called by: [Deployment_RunScreen](Deployment_RunScreen.md)

## Open questions

None recorded.
