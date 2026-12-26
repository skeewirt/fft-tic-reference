# Matrix_PlacePoint

- **Address:** `0x1400D4170`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Matrix_PlacePoint(const float *matrix, float *x, float *y, float *z, float px, float py, float pz)`
- **Callers:** MapLayer_PlaceCorners, SceneColourPair_WriteVertexColours, Unit_MouseHitTest, sub_1400D31CC, sub_1400D3460
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves a point by a matrix of Matrix_FromFixed.

## Behavior

- V: each row times the point, divided by 4096, plus the place.

## Referenced by

- Called by: [MapLayer_PlaceCorners](MapLayer_PlaceCorners.md), [Scene_ProjectPoint](Scene_ProjectPoint.md)

## Open questions

None recorded.
