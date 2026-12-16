# MapMesh_WritePictureCorners

- **Address:** `0x140254218`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long MapMesh_WritePictureCorners(unsigned short *polygons, int layer)`
- **Callers:** MapBlock_LoadTask
- **Callees:** Mem_CopyChecked

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the faces of a map or of one of its layers their places on the pictures: from the HD model where there is one, else from the original polygons.

## Behavior

- V: with an HD model (the mesh set's map number is not -1) the original data is only read for its counts; the corners come from the mesh file's texture points.
- V: without one the corners come from the original polygons, and on map 94 thirty-odd faces named in the code get the place 0, 0.

## State touched

- Calls: [Mem_CopyChecked](Mem_CopyChecked.md)

## Referenced by

- Called by: [MapBlock_LoadTask](MapBlock_LoadTask.md)
- Observed behaviours: [MapCasesByNumberWithoutEffectInHd](../behaviors/MapCasesByNumberWithoutEffectInHd.md)

## Open questions

None recorded.
