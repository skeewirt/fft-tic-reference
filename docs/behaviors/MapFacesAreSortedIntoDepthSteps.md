# MapFacesAreSortedIntoDepthSteps

- **Kind:** observed behaviour
- **Scope:** engine (battle map drawing)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapFace_DepthStep](../functions/MapFace_DepthStep.md), [Tile_NearCornerPoint](../functions/Tile_NearCornerPoint.md), [UnitSprite_DepthSort](../functions/UnitSprite_DepthSort.md), [NxdDataRefinedBgMeshPolygonRow](../structs/NxdDataRefinedBgMeshPolygonRow.md), [BattleTileRecord](../structs/BattleTileRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The faces of a battle map, the units and the cursor share one order from far to near. A map's polygon rows move single faces in it, and a tile can put its unit further back.

## Behavior

- V: a face's step comes from the depths of its corners; the number of a RefinedBgMeshPolygon row is added while the row's condition holds. A smaller step is nearer to the camera.
- V (data): 4,037 rows move 4,012 faces, up to three rows a face. The condition of row 29 of RefinedBgMeshPolygonCond holds whenever no event runs.
- V: the faces a map's draw list names (map_id, list a for quads, b for triangles) are drawn whatever views they are marked hidden from.

## Open questions

None recorded.
