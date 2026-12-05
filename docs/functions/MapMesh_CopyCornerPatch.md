# MapMesh_CopyCornerPatch

- **Address:** `0x140347FE8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapMesh_CopyCornerPatch(int quad, int corner, unsigned short *uv)`
- **Callers:** MapMesh_ApplyCornerPatches
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes one copied texture coordinate pair into the corner of a map quad record.

## Behavior

- V: corner 0..3 writes the pair into the 184-byte quad record at +20 / +21, +32 / +33, +44 / +45 or +56 / +57; any other corner value writes nothing.

## Referenced by

- Called by: [MapMesh_ApplyCornerPatches](MapMesh_ApplyCornerPatches.md)
- Observed behaviours: [MapCornerPatchLists](../behaviors/MapCornerPatchLists.md)

## Notes

Name is ours. The caller is the corner weld applier of the map loader; see the behaviour MapCornerPatchLists.

## Open questions

None recorded.
