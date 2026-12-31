# Ai_SolveArcs

- **Address:** `0x1403122E4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_SolveArcs(void *path, int *out_high, int *out_low)`
- **Callers:** Ai_TryTargetTile, ProjectilePath_Solve
- **Callees:** BattleMap_GetTileRecord, SceneObject_FindByUnitIndex, Fixed_Sqrt

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Computes the tangents of the two launch angles that bring an arcing shot to a point of the target unit.

## Behavior

- V: d is the flat distance, h how far the point aimed at lies above the start: tangent = (168 -+ the square root of (168 x 168 - d x d - 336 h)) / d, the minus sign for the low arc, written x 4096. It is the arc of ProjectileArc_HeightAt solved for its end.
- V: the point aimed at is half the target's look height above its feet; when h is out of reach or above 12 x (height + depth of the target's tile), three quarters of the look height, then the feet; when none fits it answers 0, and for a target that is no unit too (the callers then take a tangent of 1, 45 degrees).
- V (seen live 2026-12-31): a bow at a unit 140 away and 18 lower than the arrow's start gave 0.5366, the low arc to half its height of 36 (0.5367).

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [Fixed_Sqrt](Fixed_Sqrt.md)

## Referenced by

- Called by: [Ai_TryTargetTile](Ai_TryTargetTile.md), [ProjectilePath_Solve](ProjectilePath_Solve.md)
- Observed behaviours: [ArrowArcChoice](../behaviors/ArrowArcChoice.md), [ThrownAndShotThingsFly](../behaviors/ThrownAndShotThingsFly.md)

## Notes

Name is ours.

## Open questions

None recorded.
