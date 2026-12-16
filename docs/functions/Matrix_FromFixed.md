# Matrix_FromFixed

- **Address:** `0x1400D425C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Matrix_FromFixed(float *out, const void *matrix)`
- **Callers:** MapLayer_PlaceCorners, SceneColourPair_WriteVertexColours, Unit_MouseHitTest, sub_1400D2DF4
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns a matrix of nine 16-bit numbers and a place of three dwords at +20 into floats.

## Behavior

- V: the nine numbers keep their scale (4096 = 1); the place follows them at +36.

## Referenced by

- Called by: [MapLayer_PlaceCorners](MapLayer_PlaceCorners.md)

## Open questions

None recorded.
