# SceneObject_FindAtTile

- **Address:** `0x1402607E4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void *SceneObject_FindAtTile(int x, int y, int level)`
- **Callers:** Deployment_FindFreeCell, Deployment_MoveCursorToFreeCell, Deployment_PlaceUnitAtCursor, Deployment_SelectTile, Deployment_CheckMove, Deployment_DropHeldUnit, Deployment_HandleInput and others
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the scene object standing on a tile.

## Behavior

- V: walks g_SceneObjectList and returns the first object on (x, y, level), or null.
- V: there is no test for a unit: a sprite stood on a tile without one occupies it for this lookup.

## Referenced by

- Called by: [Deployment_CheckMove](Deployment_CheckMove.md), [Deployment_DropHeldUnit](Deployment_DropHeldUnit.md), [Deployment_StepState](Deployment_StepState.md)

## Open questions

None recorded.
