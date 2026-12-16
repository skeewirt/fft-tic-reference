# MapMesh_TileOfQuad

- **Address:** `0x1400DA198`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapMesh_TileOfQuad(void *mesh, void *view, int face, short *y, short *level, short *x, int a7, int a8)`
- **Callers:** TileOverlay_Rebuild, TileOverlay_RefreshMarks
- **Callees:** MapMesh_PickLevel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The tile (x, y, level) a quad of the map mesh belongs to.

## Behavior

- V: as MapMesh_TileOfTriangle, with four corners.

## State touched

- Calls: [MapMesh_PickLevel](MapMesh_PickLevel.md)

## Referenced by

- Called by: [TileOverlay_RefreshMarks](TileOverlay_RefreshMarks.md)
- Observed behaviours: [MapHighlightsAreFacesOfTheModel](../behaviors/MapHighlightsAreFacesOfTheModel.md)
- Reads file formats: [MapMeshFile](../formats/MapMeshFile.md)

## Open questions

None recorded.
