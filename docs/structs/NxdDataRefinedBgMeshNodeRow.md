# NxdDataRefinedBgMeshNodeRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_bg_mesh_node table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="fade_mode"></a>`0x8` | fade_mode | `int32` | V | Read in the code: Node fade mode; 1 selects the fade-in path (state 1, speed 1.0, node marked visible at the end), 2 and 3 select the fade-out path, 3 additionally recomputes the node's bounding mid-point, and any other value skips the fade. Observed in the stock rows: 0 to 3, 4 distinct values. |
| <a id="unknown0c"></a>`0xC` | unknown0c | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: -100 to 2, 12 distinct values. |
| <a id="refined_bg_mesh_node_invis_type"></a>`0x10` | refined_bg_mesh_node_invis_type | `int32` | V | Read in the code: Key of a RefinedBgMeshNodeInvisType row (table 312); the two 16-bit values of that row become the node's invisibility values. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="start_visible"></a>`0x14` | start_visible | `uint8` | V | Read in the code: Start-visible flag; it becomes bit 0 of the node's slot flags (a missing row defaults to 1). The fade stepper sets and clears that bit, EventScript_Run sets it, and the primitive builder only takes its row-dependent path when the bit is set (a clear bit falls through to the fixed 'state 1, command word 1' path). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="clamp_texture"></a>`0x15` | clamp_texture | `uint8` | V | Read in the code: Makes texture slot 0 of the node's primitives clamp instead of repeat: HdLayer_BuildPrimRecord emits a kind-7 draw-list record whose data is 0 when this byte is set and 1 when it is 0, and DrawList_ApplyStateRecord turns kind 7 into DrawList_SetSamplerFlag(slot 0): 0 writes address modes U and V = clamp (low bits 0xA), 1 writes wrap (0). Only read for nodes whose slot-flag bit 0 (start_visible) is set. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="interactive"></a>`0x16` | interactive | `uint8` | V | Read in the code: A per-node boolean that makes the node take part in map UI overlays and mouse hit tests; when it is 0 the overlay and hit-test code skips the node, and it also suppresses the fallback texture when set. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="own_list"></a>`0x17` | own_list | `uint8` | V | Read in the code: Node layer-list flag; it becomes bit 1 of the node's slot flags, and when the bit is clear the node's primitive is linked into the fixed list at mesh+192 instead of the node's own list. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="draw_mode_variant"></a>`0x18` | draw_mode_variant | `uint8` | V | Read in the code: Selects one of two draw modes for the node's primitives: bit 2 of the node slot flags gives draw mode 7 when the row byte is odd and 8 when it is even. Both modes use the same shader, 1010 (SHADER_ID_REFINED_BG_NONE, the unlit refined-background shader), but the draw-mode table gives mode 7 variant 2 and mode 8 variant 1; the variant selects a 24-byte depth-state record at g_CharaRenderer+147716+24*variant (float depth bias at +0, dword at +16, bytes at +20/+21) that is passed to Gpu_SetDepthState and RenderState_SetDepthBias for the batch. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataRefinedBgMeshNode](../tables/NxdDataRefinedBgMeshNode.md)
- Observed behaviours: [HdDoorsOpenByEventNumber](../behaviors/HdDoorsOpenByEventNumber.md), [MapHighlightsAreFacesOfTheModel](../behaviors/MapHighlightsAreFacesOfTheModel.md), [MapIconsShowInTheViewFromAbove](../behaviors/MapIconsShowInTheViewFromAbove.md), [MapPartsAreDrawnByTheirKind](../behaviors/MapPartsAreDrawnByTheirKind.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
