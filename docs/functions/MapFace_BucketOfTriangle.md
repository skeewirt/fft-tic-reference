# MapFace_BucketOfTriangle

- **Address:** `0x1400CB504`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MapFace_BucketOfTriangle(float *depth)`
- **Callers:** MapMesh_DrawTexturedTriangles, sub_140347764
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns the depth of a map face of three corners into its draw-order bucket, from 12 to 380: MapFace_BucketFromDepth with a third of the sum for a quarter.

## Behavior

- V: the depth is the mean of floats +8 and +12 when dword_142E80090 is set, else float +4 / 3.0; cut to an integer, shifted right by 2, kept from 12 to 380, written to the dword at +0 and returned.
- V: so one bucket is 4 units of depth. The two triangles of a square of 28 units have their middles up to 6.6 units either side of the whole square's: their buckets are up to two apart from its.

## Referenced by

- Observed behaviours: [MapFacesAreSortedIntoDepthSteps](../behaviors/MapFacesAreSortedIntoDepthSteps.md)

## Notes

Name is ours (was sub_1400CB504).

## Open questions

None recorded.
