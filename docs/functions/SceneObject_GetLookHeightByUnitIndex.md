# SceneObject_GetLookHeightByUnitIndex

- **Address:** `0x1402736D0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned int SceneObject_GetLookHeightByUnitIndex(__int16 unitIndex)`
- **Callers:** Ai_CollectObstacleUnits, Ai_TryTargetTile, SceneUnit_MeasureRange, ProjectilePath_Solve, sub_140312ED0
- **Callees:** SceneObject_FindByUnitIndex

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The same accessor as SceneObject_GetLookHeightBySlot, finding the scene object by unit index.

## Behavior

- V: finds the object with SceneObject_FindByUnitIndex; when it exists and the same flag tests pass returns byte +3 of its look's SpriteLookAttributes row, else 0.

## State touched

- Calls: [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md)

## Referenced by

- Called by: [ProjectilePath_Solve](ProjectilePath_Solve.md), [ProjectilePath_SolveStraight](ProjectilePath_SolveStraight.md)
- Observed behaviours: [ShotObstacles](../behaviors/ShotObstacles.md)

## Open questions

None recorded.
