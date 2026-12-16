# MapCasesByNumberWithoutEffectInHd

- **Kind:** observed behaviour
- **Scope:** engine (battle maps)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapMesh_ApplyCornerPatches](../functions/MapMesh_ApplyCornerPatches.md), [MapBlock_NudgeCorners](../functions/MapBlock_NudgeCorners.md), [MapMesh_WritePictureCorners](../functions/MapMesh_WritePictureCorners.md), [MapMesh_SetFaceWords](../functions/MapMesh_SetFaceWords.md), [MapBlock_ApplyLayerCommand](../functions/MapBlock_ApplyLayerCommand.md), [MapMesh_DrawTexturedTriangles](../functions/MapMesh_DrawTexturedTriangles.md), [BattleMap_LoadTiles](../functions/BattleMap_LoadTiles.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Most of what the code does for single maps by number is for the original polygons or the classic mode and never runs on an HD map.

## Behavior

- V: only without an HD model: the corner welds of maps 22, 27, 30, 47 and 50, the nudged corners of 6, 47, 50, 62, 83, 85, 92 and 115, the picture places of 94. Every stock map has a model.
- V: only in the classic mode: the hidden faces of 14, 16 and 39, a view of one face on 82, a picture place or page on 2, 23 and 34.
- V: in both: the tiles of 52 and 62 (BattleMap_LoadTiles), the ambient light of 26 and 127 and of the floors 105 to 114, the layers' pivots (MapMesh_StockNodeOffset), the tile row past the edge of map 8 in event 275, and on 53, 55 and 83 the points an effect sends its particles from, turned with the layer.
- V: only with an HD model: on 53, arrangement 1 (scene variable 48) shows the five parts 15 to 19, the default look of the magic and the propellers. Maps 15 and 33 skip the load of the HD pictures.
- V: outside the map code: map 78 shows tutorial page 227, map 56 has its own music handling when a battle is resumed.

## Open questions

None recorded.
