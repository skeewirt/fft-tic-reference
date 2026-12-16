# MapMeshFile

- **Kind:** file format
- **Extension:** `.bin`
- **Area:** [Battle](../areas/battle.md)
- **Read by:** [MapMesh_Load](../functions/MapMesh_Load.md), [MapMesh_DrawTexturedTriangles](../functions/MapMesh_DrawTexturedTriangles.md), [MapMesh_DrawTexturedQuads](../functions/MapMesh_DrawTexturedQuads.md), [MapMesh_TileOfQuad](../functions/MapMesh_TileOfQuad.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The HD model of a battle map (bg/meshes/map_NNN_mesh.bin): faces with their corners, normals, pictures, the part they belong to, the tile they stand on and the camera views they are hidden from.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="tag"></a>+0 | tag | `char[8]` | V | The format tag; +8 the map id, +12 the number of groups (1 to 9: the map and its moving pieces). 48 bytes. |
| <a id="names"></a>group | names | `char[32][32]` | V | Names of the parts. Part k takes the map's k-th RefinedBgMeshNode row. |
| <a id="counts"></a>group | counts | `u32[9]` | V | Parts, corners of textured quads, of textured triangles, of plain quads, of plain triangles, texture points, three zeros. |
| <a id="part_of_corner"></a>group | part_of_corner | `u8[]` | V | The part, one byte per corner. |
| <a id="positions"></a>group | positions | `16 bytes each` | V | Three floats and two 16-bit words. 28 units = one tile, 12 = one height step, y is negative upward. |
| <a id="normals"></a>group | normals | `s16[4] each` | V | 4096 = 1. |
| <a id="links"></a>group | links | `32 bytes each` | V | The corner's texture point, 0, the texture slot; the rest 0. Textured corners only. |
| <a id="texture_points"></a>group | texture_points | `28 bytes each` | V | The slot, u, v (0 to 1), 16 bytes that are not read. |
| <a id="repeats"></a>group | repeats | `f64[32][2]` | V | Per texture slot, how often its picture repeats over u and v. |

## Behavior

- V: the first corner's low word is the face's tile: x << 8 | y << 1 | level, 0xFFFE for none.
- V: the last corner's low word is the visibility: bits 2..9 = hidden from view 1..8 (behaviour MapFacesHideByTheCamerasEighth). V: bit 0 = the face takes the scene's light after its normals (MapMesh_DrawTexturedTriangles); set on 63,349 stock faces. V (data): bits 10 to 13 are set on about 2,000 faces, bit 15 on 77,806; the drawing code tests one of the bits 2..9 only. Plain faces carry the word too.
- V (data): the second corner's high word is a number below the count of original polygons or 0xFFFF; the third corner of most textured quads carries 0xBBBB. ? who reads them.
- V: a face is named by its group, its kind and its number among the faces of that kind: in the RefinedBgMeshPolygon rows (MapFacesAreNamedByPlace), the two draw lists of a map and the corner welds.
- V: room in memory: 4096 corners of each of the four kinds in a group, 8192 texture points, 9 groups, 32 parts; 21 texture slots have pictures.
- V (data): all 108 stock meshes follow this layout to the last byte.
- V (tested live 2026-12-15): the loader and the renderer take any faces in this layout; units stand by the tile grid alone, whatever the model draws.

## Referenced by

- Observed behaviours: [MapFacesAreNamedByPlace](../behaviors/MapFacesAreNamedByPlace.md), [MapFacesHideByTheCamerasEighth](../behaviors/MapFacesHideByTheCamerasEighth.md), [MapHighlightsAreFacesOfTheModel](../behaviors/MapHighlightsAreFacesOfTheModel.md)

## Open questions

? what bits 10 to 13 and 15 of the visibility word select.
