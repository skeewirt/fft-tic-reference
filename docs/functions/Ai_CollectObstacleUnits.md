# Ai_CollectObstacleUnits

- **Address:** `0x1403124E8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_CollectObstacleUnits(int a, int b, void *out)`
- **Callers:** Ai_TryTargetTile, ProjectilePath_Solve, sub_140312ED0
- **Callees:** SceneUnit_BuildPoint

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the units that can block a line or arc between units a and b.

## Behavior

- V: every placed unit except a and b, skipping units with +0x61 & 0x04 (Jumping) or +0x1B4 & 0x40, is written with its point and size into `out`.

## State touched

- Calls: [SceneUnit_BuildPoint](SceneUnit_BuildPoint.md)

## Referenced by

- Called by: [Ai_TryTargetTile](Ai_TryTargetTile.md), [ProjectilePath_Solve](ProjectilePath_Solve.md), [ProjectilePath_SolveStraight](ProjectilePath_SolveStraight.md)
- Observed behaviours: [PerUnitArraysInsideBattleObjectsAreTwentyOneWide](../behaviors/PerUnitArraysInsideBattleObjectsAreTwentyOneWide.md), [ShotObstacles](../behaviors/ShotObstacles.md)

## Notes

Name is ours.

## Open questions

None recorded.
