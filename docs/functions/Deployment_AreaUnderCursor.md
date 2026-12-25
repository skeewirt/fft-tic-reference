# Deployment_AreaUnderCursor

- **Address:** `0x1401F3060`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Deployment_AreaUnderCursor(void *state, void **cellOut)`
- **Callers:** Deployment_AdvanceToNextPlace, Deployment_MoveCursorToFreeCell, Deployment_SelectTile, Deployment_DropHeldUnit, Deployment_StepState, Deployment_HandleInput
- **Callees:** SceneVar_Read, Deployment_LoadAreaPlacement

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the deployment area whose open cell the tile cursor is on.

## Behavior

- V: sets state +0x0C to that area, or -1, and can return the cell record.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [Deployment_LoadAreaPlacement](Deployment_LoadAreaPlacement.md)

## Referenced by

- Called by: [Deployment_AdvanceToNextPlace](Deployment_AdvanceToNextPlace.md), [Deployment_DropHeldUnit](Deployment_DropHeldUnit.md), [Deployment_StepState](Deployment_StepState.md)

## Open questions

None recorded.
