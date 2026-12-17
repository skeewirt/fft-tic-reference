# MapMesh_NodeMode

- **Address:** `0x1400C9324`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `int MapMesh_NodeMode(void *mesh, int node)`
- **Callers:** sub_1400D56A4, MapMesh_StepNodeFades, sub_1400C9380, MapMesh_StepNodeFrames, sub_1401F65E4, sub_14025861C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the fade mode of a mesh node: the RefinedBgMeshNode row's dword +8, or 0 when the node has no row.

## Behavior

- V: returns the row dword +8 (0x1400C9373), 0 when the row is missing.
- V: users: sub_1400D56A4 (mode 1 -> state 1 with 1.0; modes 2 and 3 -> state 2), MapMesh_StepNodeFades 0x1400C97BC (mode 1 sets the node visible at the end; modes 2 and 3 clear it), sub_1400C9380 (mode 3 only), MapMesh_StepNodeFrames 0x1400C946C, sub_1401F65E4 and sub_14025861C (tests for mode 3).

## Referenced by

- Called by: [MapMesh_DrawTexturedTriangles](MapMesh_DrawTexturedTriangles.md)
- Observed behaviours: [MapIconsShowInTheViewFromAbove](../behaviors/MapIconsShowInTheViewFromAbove.md), [MapPartsAreDrawnByTheirKind](../behaviors/MapPartsAreDrawnByTheirKind.md)
- Resolves registries: [MapMeshNodeFadeModes](../registries/MapMeshNodeFadeModes.md)

## Open questions

None recorded.
