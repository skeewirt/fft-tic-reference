# Deployment_StepState

- **Address:** `0x1401F16F4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Deployment_StepState(void *state)`
- **Callers:** Deployment_RunScreen, sub_140209218
- **Callees:** SceneObject_FindAtTile, DeploymentGrid_CommenceCheck, Announce_RaiseWithBattleArgs, Deployment_ConfirmPlacement, Deployment_UpdateCarousel, Deployment_AreaUnderCursor, Deployment_CountPlaced, Deployment_AdvanceToNextPlace

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the placement steps of the deployment screen and the Commence dialog.

## Behavior

- V: on Yes it runs DeploymentGrid_CommenceCheck again; on answer 1 it numbers the placed units and sets the step counter (state +0x30) to 400, which leads to battle state 84.
- V: notices are raised for the check results 2, 3, 6, 7 and 8 only; on a check result of 0, Yes closes the dialog and raises no notice.

## State touched

- Calls: [SceneObject_FindAtTile](SceneObject_FindAtTile.md), [DeploymentGrid_CommenceCheck](DeploymentGrid_CommenceCheck.md), [Announce_RaiseWithBattleArgs](Announce_RaiseWithBattleArgs.md), [Deployment_ConfirmPlacement](Deployment_ConfirmPlacement.md), [Deployment_UpdateCarousel](Deployment_UpdateCarousel.md), [Deployment_AreaUnderCursor](Deployment_AreaUnderCursor.md), [Deployment_CountPlaced](Deployment_CountPlaced.md), [Deployment_AdvanceToNextPlace](Deployment_AdvanceToNextPlace.md)

## Referenced by

- Called by: [Deployment_RunScreen](Deployment_RunScreen.md)

## Open questions

None recorded.
