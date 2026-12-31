# Ai_ArcPathClear

- **Address:** `0x14031278C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_ArcPathClear(void *path, int angle)`
- **Callers:** Ai_TryTargetTile, ProjectilePath_Solve
- **Callees:** ProjectilePath_HitTest, ProjectileArc_HeightAt, Math_BuildRotationMatrix, Math_RotateTranslateVector

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Walks an arc from the user to the target and tells whether no obstacle unit is hit.

## Behavior

- V: steps along the arc and tests each point against the obstacle list with ProjectilePath_HitTest; returns 1 when clear.
- V: the step is that of the flight (7.375 x the cosine of the launch angle), the height ProjectileArc_HeightAt; the count of steps goes to dword_14186D770: the distance over the step, rounded up, or the step that hit.

## State touched

- Calls: [ProjectilePath_HitTest](ProjectilePath_HitTest.md), [ProjectileArc_HeightAt](ProjectileArc_HeightAt.md), [Math_BuildRotationMatrix](Math_BuildRotationMatrix.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md)

## Referenced by

- Called by: [Ai_TryTargetTile](Ai_TryTargetTile.md), [ProjectilePath_Solve](ProjectilePath_Solve.md)
- Observed behaviours: [ArrowArcChoice](../behaviors/ArrowArcChoice.md)

## Notes

Name is ours.

## Open questions

None recorded.
