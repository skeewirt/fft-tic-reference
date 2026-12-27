# MapFacesAreSortedIntoDepthSteps

- **Kind:** observed behaviour
- **Scope:** engine (battle map drawing)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapFace_DepthStep](../functions/MapFace_DepthStep.md), [MapFace_BucketFromDepth](../functions/MapFace_BucketFromDepth.md), [MapFace_BucketOfTriangle](../functions/MapFace_BucketOfTriangle.md), [MapFace_AddCornerDepth](../functions/MapFace_AddCornerDepth.md), [Tile_NearCornerPoint](../functions/Tile_NearCornerPoint.md), [UnitSprite_DepthSort](../functions/UnitSprite_DepthSort.md), [NxdDataRefinedBgMeshPolygonRow](../structs/NxdDataRefinedBgMeshPolygonRow.md), [BattleTileRecord](../structs/BattleTileRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The faces of a battle map, the units and the cursor share one order from far to near. A map's polygon rows move single faces in it, and a tile can put its unit further back.

## Behavior

- V: a face's step comes from the depths of its corners; the number of a RefinedBgMeshPolygon row is added while the row's condition holds. A smaller step is nearer to the camera.
- V (2026-12-26): the step is the mean depth of the face's corners divided by 4, cut to a whole number (MapFace_BucketFromDepth for quads, MapFace_BucketOfTriangle for triangles; VideoState_InitDefaults leaves dword_142E80090, the switch to the middle between nearest and farthest corner, at 0).
- V (2026-12-26): a lit highlight square comes at most two steps nearer. The near half of a tile of ground that is two triangles lies 6 to 7 units, up to two steps, nearer than the whole tile, so under a square of one face it can be drawn after it. V (seen live 2026-12-26): that half of the square is then dark with a black edge, for it was laid over the empty background, and it comes and goes with the camera's place.
- I: that is why the game's own squares are two faces where the ground is two (3,075 of them).
- V (data): 4,037 rows move 4,012 faces, up to three rows a face. The condition of row 29 of RefinedBgMeshPolygonCond holds whenever no event runs.
- V: the faces a map's draw list names (map_id, list a for quads, b for triangles) are drawn whatever views they are marked hidden from.

## Open questions

None recorded.
