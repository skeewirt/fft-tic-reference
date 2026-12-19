# TileOverlay_RefreshMarks

- **Address:** `0x140255884`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long TileOverlay_RefreshMarks(void)`
- **Callers:** SceneColourPair_WriteVertexColours
- **Callees:** MapMesh_NodeFlag16, MapMesh_TileOfTriangle, MapMesh_TileOfQuad, TileMarks_ToOverlayIds

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the faces of the map's interactive parts the mark of their tile when the marks have changed.

## Behavior

- V: runs only when the change flag at g_GameUIManager + 6556 is set, and clears it.
- V: goes over the textured triangles and then the textured quads; a face is used when its part has the interactive flag (MapMesh_NodeFlag16).
- V: the face's tile comes from MapMesh_TileOfTriangle / MapMesh_TileOfQuad, the mark from TileMarks_ToOverlayIds at x + y * width + 256 * level.
- V: like TileOverlay_Rebuild it walks the squares of the map's own group only (0 to the first group record's counts, group 0's model and part table): a square in another group never gets its tile's marks.

## State touched

- Calls: [MapMesh_NodeFlag16](MapMesh_NodeFlag16.md), [MapMesh_TileOfTriangle](MapMesh_TileOfTriangle.md), [MapMesh_TileOfQuad](MapMesh_TileOfQuad.md), [TileMarks_ToOverlayIds](TileMarks_ToOverlayIds.md)

## Referenced by

- Observed behaviours: [MapHighlightsAreFacesOfTheModel](../behaviors/MapHighlightsAreFacesOfTheModel.md), [MapSquaresAreLookedForInTheMapsOwnGroup](../behaviors/MapSquaresAreLookedForInTheMapsOwnGroup.md), [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md), [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
