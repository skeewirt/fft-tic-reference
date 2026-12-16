# MapMesh_NodeIsInvisible

- **Address:** `0x1400C9244`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `bool MapMesh_NodeIsInvisible(void *mesh, unsigned node, unsigned value)`
- **Callers:** MapMesh_DrawTexturedTriangles, MapMesh_DrawTexturedQuads, sub_140347764, sub_140347B8C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tests a mesh node's two invisibility thresholds against a value and says whether its primitive is skipped.

## Behavior

- V: needs mesh +294924 != -1 and node < 32. When the slot's first threshold (slot +4, from the RefinedBgMeshNodeInvisType row +8) is >= 0 it walks the static table qword_14114A4E8 (entries of three bytes plus one pad byte) and returns 1 when an entry has all three bytes <= the value.
- V: else when the second threshold (slot +6, from the row +0xA) is >= 0 and the value as a float is >= the float at g_CharaRenderer + 147516 it returns 1; else 0.
- V: the four users skip the node's primitive when it returns 1: MapMesh_DrawTexturedTriangles, MapMesh_DrawTexturedQuads, sub_140347764, sub_140347B8C.
- V: the three-byte table is the live two-colour scene background pair (qword_14114A4E8, bytes 1, 2 and the pad of each colour) and the float at +147516 is a fixed 4096.0 (see the supplement below).
- V: the 'static three-byte table' is the live two-colour scene background pair qword_14114A4E8: colour 1 in its bytes 0..2, colour 2 in bytes 4..6, pad bytes 3 and 7 (written by SceneColourPair_SetTarget and sub_1402F5428; read as green / blue / pad groups starting at the pair's byte 1 with a stride of 4 up to byte_14114A4F1). The group (colour G, colour B, pad) of each colour is compared with the value; the pad byte is 255 in the static image.
- V: the float at g_CharaRenderer +147516 is a fixed 4096.0 (stored once by the renderer's initialiser; its only reader is this function at 0x1400C92B6), so the second threshold is a cut-off against 4096.

## State touched

- Reads: [MapMeshNodeSlot.invisible_threshold_1](../structs/MapMeshNodeSlot.md#invisible_threshold_1), [MapMeshNodeSlot.invisible_threshold_2](../structs/MapMeshNodeSlot.md#invisible_threshold_2)

## Referenced by

- Called by: [MapMesh_DrawTexturedTriangles](MapMesh_DrawTexturedTriangles.md)
- Observed behaviours: [MapMeshNodesHideByTheSceneColourPairOrAFixedDistance](../behaviors/MapMeshNodesHideByTheSceneColourPairOrAFixedDistance.md)

## Open questions

None recorded.
