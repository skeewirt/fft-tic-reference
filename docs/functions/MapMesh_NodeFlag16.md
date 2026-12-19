# MapMesh_NodeFlag16

- **Address:** `0x1400C92C8`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `bool MapMesh_NodeFlag16(void *mesh, int node)`
- **Callers:** TileOverlay_Rebuild, Unit_MouseHitTest, TileOverlay_RefreshMarks, HdLayer_BuildTextures
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the byte +0x16 of a mesh node's RefinedBgMeshNode row (0 when there is no row): whether the node takes part in overlays and mouse picking.

## Behavior

- V: returns the row byte +0x16 (0x1400C9317).
- V: users: TileOverlay_Rebuild (0x1400D912E, 0x1400D9275: an overlay entry only when non-zero), Unit_MouseHitTest (0x1401F7015, 0x1401F72D7) and TileOverlay_RefreshMarks (a hit entry only when non-zero), HdLayer_BuildTextures (0x140416DA4: the fallback texture only when zero).
- I: the column is an 'interactive' switch (overlay and hit-test participation); the name rests on those users.

## Referenced by

- Called by: [TileOverlay_RefreshMarks](TileOverlay_RefreshMarks.md)
- Observed behaviours: [MapPartsAreDrawnByTheirKind](../behaviors/MapPartsAreDrawnByTheirKind.md), [MapSquaresAreLookedForInTheMapsOwnGroup](../behaviors/MapSquaresAreLookedForInTheMapsOwnGroup.md)

## Open questions

None recorded.
