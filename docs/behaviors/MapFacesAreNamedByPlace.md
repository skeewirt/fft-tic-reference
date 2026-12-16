# MapFacesAreNamedByPlace

- **Kind:** observed behaviour
- **Scope:** engine (battle map drawing)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapMesh_ApplyPolygonRows](../functions/MapMesh_ApplyPolygonRows.md), [MapMesh_ApplyCornerPatches](../functions/MapMesh_ApplyCornerPatches.md), [MapDrawLists_Load](../functions/MapDrawLists_Load.md), [MapMesh_DrawTexturedTriangles](../functions/MapMesh_DrawTexturedTriangles.md), [MapMeshFile](../formats/MapMeshFile.md), [NxdDataRefinedBgMeshPolygonRow](../structs/NxdDataRefinedBgMeshPolygonRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Tables and code name a face of the map's model by its number among the faces of its kind, so the order of the faces in the mesh file has a meaning.

## Behavior

- V: a RefinedBgMeshPolygon row names group, kind (60 textured quad, 52 textured triangle, 40 plain quad, 32 plain triangle) and number. Its 16-bit value is added to the face's draw depth while the row's condition holds: a story event's number is in the condition's list, or, with no event, the condition's flag is set. So a face goes before or behind the units in one scene.
- V (data): 4,037 rows, all for group 0: 3,160 quads, 839 triangles, 38 of kind 0 (no effect). Most common values 6, 1 and 3; 235 are negative.
- V: the two lists of a map's draw index row name textured quads (list A) and textured triangles (list B) that are drawn even where the view or the screen test would leave them out.
- V: the corner welds of maps 22, 27, 30, 47 and 50 name quads and triangles by number; triangle 58 of map 23 and triangle 2 in events 45 and 154 are compared in the drawing code.

## Open questions

None recorded.
