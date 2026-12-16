# ProjectilePath_Solve

- **Address:** `0x1403129E0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned int ProjectilePath_Solve(int user, short *tile, unsigned int target)`
- **Callers:** sub_140280170
- **Callees:** Ai_CollectObstacleUnits, SceneUnit_BuildPoint, Ai_SolveArcs, Ai_ArcPathClear, SceneObject_GetLookHeightByUnitIndex, BattleMap_GetTileRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds which of the two arcs of a shot reaches a unit or a tile, and what stops it.

## Behavior

- V: the path starts at two thirds of the user's height. A tile target is aimed at its middle, at height + depth (the water's surface).
- V: the low arc is tried first (Ai_SolveArcs, Ai_ArcPathClear), then the high one; a clear arc returns the target.
- V: when both are blocked it returns the unit in the way when that unit is on the other side, else -1 or the blocker of the second arc.

## State touched

- Calls: [Ai_CollectObstacleUnits](Ai_CollectObstacleUnits.md), [SceneUnit_BuildPoint](SceneUnit_BuildPoint.md), [Ai_SolveArcs](Ai_SolveArcs.md), [Ai_ArcPathClear](Ai_ArcPathClear.md), [SceneObject_GetLookHeightByUnitIndex](SceneObject_GetLookHeightByUnitIndex.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Open questions

None recorded.
