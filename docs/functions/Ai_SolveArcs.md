# Ai_SolveArcs

- **Address:** `0x1403122E4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_SolveArcs(void *path, int *out_high, int *out_low)`
- **Callers:** Ai_TryTargetTile, ProjectilePath_Solve
- **Callees:** BattleMap_GetTileRecord, SceneObject_FindByUnitIndex, Fixed_Sqrt

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Computes the two launch angles of an arcing action between two points, kept under the tile ceiling.

## Behavior

- I: under the tile ceiling (tile record +2 / +3) it tries peak heights of 2/4, 3/4 and 0 of the span and returns the two angles (math read in the decompilation, not traced live).

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [Fixed_Sqrt](Fixed_Sqrt.md)

## Referenced by

- Called by: [Ai_TryTargetTile](Ai_TryTargetTile.md), [ProjectilePath_Solve](ProjectilePath_Solve.md)
- Observed behaviours: [ArrowArcChoice](../behaviors/ArrowArcChoice.md)

## Notes

Name is ours.

## Open questions

None recorded.
