# MapLayer_GetModel

- **Address:** `0x14027A46C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `const void *MapLayer_GetModel(int layer)`
- **Callers:** MapLayer_PlaceCorners, MapMesh_DrawTexturedQuads, MapMesh_DrawTexturedTriangles, SceneColourPair_WriteVertexColours, TileOverlay_Rebuild, TileOverlay_RefreshMarks, Unit_MouseHitTest, sub_140257C74, sub_14025861C, sub_1402590AC, sub_1402595C8, sub_14027AA3C, sub_14027AA9C, sub_140347764, sub_140347B8C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers the model record of one of the battle map's layers, 0 when it has none.

## Behavior

- V: the record is 16 bytes of a list; its first word is 0 for a layer without a model.
- V: SceneColourPair_WriteVertexColours draws layers 1 to 8 only when it answers one and the layer's motion 0 has a first step.

## Referenced by

- Called by: [MapLayer_PlaceCorners](MapLayer_PlaceCorners.md)

## Open questions

None recorded.
