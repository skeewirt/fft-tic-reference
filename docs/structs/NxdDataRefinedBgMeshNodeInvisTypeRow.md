# NxdDataRefinedBgMeshNodeInvisTypeRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_bg_mesh_node_invis_type table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="scene_color_cutoff"></a>`0x8` | scene_color_cutoff | `int16` | V | Read in the code: A 16-bit colour cutoff that hides the mesh node: MapMesh_NodeIsInvisible walks two 3-byte groups at qword_14114A4E8+1 (4-byte stride) and returns 1 when every byte of one group is at or below the value. qword_14114A4E8 is not a static table: it is the live scene two-colour background pair (colour 1 in bytes 0..2, colour 2 in bytes 4..6). The groups tested are green, blue and the pad byte of colour 1, then the same bytes of colour 2, so the node is skipped while the scene background colour is at or below the row value. The pad bytes are 0xFF in the static image, so on untouched data the test needs a value of at least 255. Observed in the stock rows: 0 in every row. |
| <a id="render_distance_cutoff"></a>`0xA` | render_distance_cutoff | `int16` | V | Read in the code: A distance/scale cutoff that hides the mesh node: when the 16-bit value is >= 0 and, converted to float, is greater than or equal to the renderer float at g_CharaRenderer+147516 (0x2403C), MapMesh_NodeIsInvisible returns 1 and the node's primitive is skipped. That renderer float is initialised to 4096.0f (0x45800000) by CharaRenderer_Init and is not written anywhere else, so the test is effectively 'value >= 4096.0'. Observed in the stock rows: 2048 in every row. |

## Referenced by

- Described by tables: [NxdDataRefinedBgMeshNodeInvisType](../tables/NxdDataRefinedBgMeshNodeInvisType.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
