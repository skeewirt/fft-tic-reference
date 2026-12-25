# Deployment_AdvanceToNextPlace

- **Address:** `0x1401F3394`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Deployment_AdvanceToNextPlace(void *state)`
- **Callers:** sub_1401EF0D8, Deployment_StepState
- **Callees:** Deployment_CompactPlaced, Deployment_AreaUnderCursor, Deployment_CountPlaced, Deployment_LoadAreaPlacement, Deployment_FindFreeCell, SceneVar_Read, Deployment_SelectArea, Deployment_CountUnitsInArea, Deployment_SelectNextUnplaced

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

After a placement, moves the tile cursor to the next free cell of a group with room and the selection to the next unit not placed.

## Behavior

- V: returns 1 when both are found, 0 when no group has a free cell, -1 when the capacity is reached or no unit is left.

## State touched

- Calls: [Deployment_CompactPlaced](Deployment_CompactPlaced.md), [Deployment_AreaUnderCursor](Deployment_AreaUnderCursor.md), [Deployment_CountPlaced](Deployment_CountPlaced.md), [Deployment_LoadAreaPlacement](Deployment_LoadAreaPlacement.md), [Deployment_FindFreeCell](Deployment_FindFreeCell.md), [SceneVar_Read](SceneVar_Read.md), [Deployment_SelectArea](Deployment_SelectArea.md), [Deployment_CountUnitsInArea](Deployment_CountUnitsInArea.md), [Deployment_SelectNextUnplaced](Deployment_SelectNextUnplaced.md)

## Referenced by

- Called by: [Deployment_StepState](Deployment_StepState.md), [sub_1401EF0D8](sub_1401EF0D8.md)

## Open questions

None recorded.
