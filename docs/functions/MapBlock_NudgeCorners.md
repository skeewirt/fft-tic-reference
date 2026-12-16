# MapBlock_NudgeCorners

- **Address:** `0x1403481F0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned long MapBlock_NudgeCorners(void *a1, char layer, char quad, int polygon, short *x1, short *y1, short *z1, short *w1, short *x2, short *y2, short *z2, short *w2, short *x3, short *y3, short *z3, short *w3)`
- **Callers:** MapBlock_ApplyLayerCommand
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves single corners of the original polygons of maps 47, 50, 83, 85 and 115 by a unit or two, to close gaps.

## Behavior

- V: looks the polygon up in a table of five maps at 0x14068BB70 (map, count, list of 32-byte records: layer, kind, polygon, then the change of each corner) and adds the record's numbers.
- V: MapBlock_ApplyLayerCommand calls it for the original polygons only; a map with an HD model is drawn from the mesh file.

## Referenced by

- Observed behaviours: [MapCasesByNumberWithoutEffectInHd](../behaviors/MapCasesByNumberWithoutEffectInHd.md)

## Open questions

None recorded.
