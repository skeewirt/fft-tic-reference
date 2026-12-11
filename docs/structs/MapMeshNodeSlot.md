# MapMeshNodeSlot

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 36 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One of the 32 node slots of a loaded map mesh set (36 bytes each, starting at mesh +5764996): the start flags a RefinedBgMeshNode row gives the node and the two invisibility thresholds of its RefinedBgMeshNodeInvisType row.

## Fields

| Offset | Field | Type | Conf | Meaning | Read by |
|---|---|---|---|---|---|
| <a id="flags"></a>`0x0` | flags | `uint32` | V | Bit 0 = the node starts visible (row byte +0x14; 1 when the node has no row; also set for every node index below 32 found in the four per-layer index arrays). Bit 1 = from row byte +0x17: clear sends the node's primitive to the fixed list at mesh +192 (0x140346C95..0x140346CA6). Bit 2 = from row byte +0x18: set means layer command value 7, clear 8. |  |
| <a id="invisible_threshold_1"></a>`0x4` | invisible_threshold_1 | `int16` | V | From RefinedBgMeshNodeInvisType +8 (-1 = none): when >= 0, MapMesh_NodeIsInvisible walks a static three-byte table and hides the node when an entry's bytes are all <= the tested value. | [MapMesh_NodeIsInvisible](../functions/MapMesh_NodeIsInvisible.md) |
| <a id="invisible_threshold_2"></a>`0x6` | invisible_threshold_2 | `int16` | V | From RefinedBgMeshNodeInvisType +0xA (-1 = none): when >= 0, the node is hidden when the tested value as a float is >= the renderer float at g_CharaRenderer +147516. | [MapMesh_NodeIsInvisible](../functions/MapMesh_NodeIsInvisible.md) |

## Behavior

- V: MapMesh_InitNodeFlags fills the slots: slot k takes the k-th row of the map's RefinedBgMeshNode rows (by position).
- V: MapMesh_NodeIsInvisible (0x1400C9244) is the only reader of the thresholds; HdLayer_BuildPrimRecord reads bit 0 (0x140417A8C) and sub_140346728 reads bit 1.

## Notes

The row-side columns (fade_mode, start_visible, interactive, own_list) are documented with their readers on MapMesh_InitNodeFlags, MapMesh_NodeMode and MapMesh_NodeFlag16.

## Open questions

? what the fixed list at mesh +192 draws and what layer command values 7 and 8 mean; ? what the three-byte table at qword_14114A4E8 holds.
