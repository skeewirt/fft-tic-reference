# MapFace_DepthStep

- **Address:** `0x1400C9BD0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned int MapFace_DepthStep(void *meshSet, int step, char kind, int layer, int face, void **corners, float *depths)`
- **Callers:** MapMesh_DrawTexturedTriangles, MapMesh_DrawTexturedQuads, sub_140347764, sub_140347B8C
- **Callees:** BattleMap_GetTileRecord, sub_140262808, Tile_NearCornerPoint, sub_1400D3150

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a face of the battle map its place in the draw order: the step worked out from its corners, moved for a lit highlight square and by the map's polygon rows.

## Behavior

- V: the step is the caller's (from the face's corners' depths); a smaller step is nearer to the camera.
- V: a face whose highlight word (+22 of its record) has a bit from 6 up, a lit square, is taken nearer: to its nearest corner, by two steps at most, or to one step behind the place units stand on its tile (Tile_NearCornerPoint), whichever is later. The tile is the one written in the face (+6, 0xFFFE none).
- V: with the polygon flag of the mesh set (+294920) on, the face's number from the map's RefinedBgMeshPolygon rows is added: by kind (0x3C textured quads, 0x34 textured triangles, 0x28 plain quads, 0x20 plain triangles), layer and number, 0x4000 bytes a kind and 16,384 numbers a layer.

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [sub_140262808](sub_140262808.md), [Tile_NearCornerPoint](Tile_NearCornerPoint.md)

## Referenced by

- Observed behaviours: [MapFacesAreSortedIntoDepthSteps](../behaviors/MapFacesAreSortedIntoDepthSteps.md), [MapModelStorageHoldsFourThousandFacesAKind](../behaviors/MapModelStorageHoldsFourThousandFacesAKind.md)

## Notes

The callers skip it when the renderer's dword +153008 is 1; CharaRenderer_Init leaves it 0 in the shipped game.

## Open questions

None recorded.
