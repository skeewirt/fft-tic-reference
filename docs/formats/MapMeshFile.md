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

- V: the first corner's low word is the face's tile: x << 8 | y << 1 | level, 0xFFFE for none. With an HD model only the faces of interactive parts, the highlight squares, are asked for it (TileOverlay_Rebuild, TileOverlay_RefreshMarks, Unit_MouseHitTest, and MapFace_DepthStep for a lit one).
- V (data): other faces that look up and lie on a tile's top carry that tile all the same (12,410 of about 13,900); walls and the rest carry none.
- V: the last corner's low word is the face's flags. Bits 2..9 = hidden from view 1..8 (behaviour MapFacesHideByTheCamerasEighth). Bit 15 = the face is lit by the scene's light after its normals. Bit 0 is a working copy of bit 15 that every load makes anew (MapMesh_SetFaceWords). Bits 10 to 13 are set on about 2,000 faces and tested by nothing. Bits 1 and 14 are always 0.
- V: a textured face without bit 15 counts as fully lit, with the ambient on top: it is drawn about twice as bright and no light changes it (tested live 2026-12-16). V (data): 44 stock faces are such, on maps 104 (36), 57, 10, 68 and 18: the pool of light before an open door, a candle.
- V: the second corner's low word becomes the face's highlight word, which the tile marks write in play; it is 0 in every file. The third corner's low word (0xBBBB on most textured quads) is copied and read by nothing. The high words are not copied to the faces in play: the second corner's is a number below the count of original polygons or 0xFFFF, the others 0 or 0xFFFF. I: left over from making the files.
- V: a face is named by its group, its kind and its number among the faces of that kind: in the RefinedBgMeshPolygon rows (MapFacesAreNamedByPlace), the two draw lists of a map and the corner welds.
- V: room in memory: 4096 corners of each of the four kinds in a group, 8192 texture points, 9 groups, 32 parts; 21 texture slots have pictures.
- V (data): all 108 stock meshes follow this layout to the last byte.
- V (tested live 2026-12-15): the loader and the renderer take any faces in this layout; units stand by the tile grid alone, whatever the model draws.

## Referenced by

- Observed behaviours: [BattleMapHoldsTwoLevelsOf256Tiles](../behaviors/BattleMapHoldsTwoLevelsOf256Tiles.md), [MapFacesAreNamedByPlace](../behaviors/MapFacesAreNamedByPlace.md), [MapFacesHideByTheCamerasEighth](../behaviors/MapFacesHideByTheCamerasEighth.md), [MapHighlightsAreFacesOfTheModel](../behaviors/MapHighlightsAreFacesOfTheModel.md), [MapLayerMotions](../behaviors/MapLayerMotions.md), [MapLightingPicturesLieOverTheirSlotOnce](../behaviors/MapLightingPicturesLieOverTheirSlotOnce.md), [MapPartsAreDrawnByTheirKind](../behaviors/MapPartsAreDrawnByTheirKind.md)

## Open questions

None recorded.
