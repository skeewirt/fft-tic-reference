# MapCornerPatchRecord

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One 16-byte record of a map's corner weld list: it welds the corner of a map quad to a vertex of a map triangle and hides the triangle. The records are not unit presets.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="quad_index"></a>`0x0` | quad_index | `int32` | V | Selects a 184-byte record in each of two arrays (0x140E72BE0 and 0x141026348, stride 0xB8) and the 4-entry group of the 8-byte vertex tables word_141183740 and word_140D8ECC6 (entry 4 x quad + corner). |
| <a id="corner"></a>`0x4` | corner | `int32` | V | Corner 0..3: the copied u / v pair goes to the quad record at +20 / +21 (corner 0), +32 / +33 (1), +44 / +45 (2), +56 / +57 (3); any other value writes no u / v but the vertex tables are still written at 4 x quad + corner. |
| <a id="triangle_index"></a>`0x8` | triangle_index | `int32` | V | Selects the byte pairs at 0x140F9635C, 0x140F96368 and 0x140F96374 plus 144 x triangle (I: a 144-byte record based at 0x140F96300 with u / v at +0x5C, +0x68, +0x74) and the 3-entry group of the vertex tables qword_14116B740 and unk_140DC6CC0 (entry 3 x triangle + vertex). |
| <a id="vertex"></a>`0xC` | vertex | `int32` | V | Vertex 0..2 picks the byte pair at 0x140F9635C (0), 0x140F96368 (1) or 0x140F96374 (2) plus 144 x triangle; any other value leaves the u / v of the previous record (stale stack: the branch at 0x1403480E0 skips the stores) and still indexes the vertex tables with 3 x triangle + vertex. |

## Behavior

- V: per record both 184-byte records' corner gets the triangle vertex's u / v; word_141183740[4q + c] = the low word of qword_14116B740[3t + v]; word_140D8ECC6[4q + c] = word +6 of unk_140DC6CC0[3t + v]; then the triangle's flag word (word_14116B74E + 24 x t, +14 of its 24-byte group) is set to -1, which the per-triangle passes (sub_140249D8C, SceneColourPair_WriteVertexColours, sub_14024BD34, TileOverlay_RefreshMarks, ...) treat as skip (they test >= 0).
- I: the 3-entry groups are the map mesh's triangle vertices and the 4-entry groups its quad vertices (sub_140254F48 walks them by the per-block counts qword_14114B1D8 and qword_14114B1E8); so a record welds quad corner (q, c) to triangle vertex (t, v) and hides triangle t. That the 144-byte and 184-byte records are textured triangle and quad polygons is also inferred.
- M: stock lists (quad, corner, triangle, vertex): map 22: (19,1,30,1), (19,1,31,1); map 27: (226,1,85,1), (226,1,86,1); map 30: (5,2,31,2), (5,3,30,1), (5,3,29,1); map 47: (8,3,41,1), (8,3,40,1); map 50: (113,2,59,2), (114,0,20,0), (115,3,58,1), (115,3,19,2), (117,2,21,1), (117,2,16,2).

## Referenced by

- Observed behaviours: [MapCornerPatchLists](../behaviors/MapCornerPatchLists.md)
- Read by: [MapMesh_ApplyCornerPatches](../functions/MapMesh_ApplyCornerPatches.md)

## Open questions

? what the welds look like in play (which seams the stock maps hide).
