# Ai_ArcPathClear

- **Address:** `0x14031278C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_ArcPathClear(void *path, int angle)`
- **Callers:** Ai_TryTargetTile, ProjectilePath_Solve
- **Callees:** ProjectilePath_HitTest, sub_140312424, Math_BuildRotationMatrix, Math_RotateTranslateVector

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Walks an arc from the user to the target and tells whether no obstacle unit is hit.

## Behavior

- V: steps along the arc and tests each point against the obstacle list with ProjectilePath_HitTest; returns 1 when clear.
- I: the exact step geometry.

## State touched

- Calls: [ProjectilePath_HitTest](ProjectilePath_HitTest.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md)

## Referenced by

- Called by: [Ai_TryTargetTile](Ai_TryTargetTile.md), [ProjectilePath_Solve](ProjectilePath_Solve.md)
- Observed behaviours: [ArrowArcChoice](../behaviors/ArrowArcChoice.md)

## Notes

Name is ours.

## Open questions

None recorded.
