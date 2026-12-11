# MapMesh_NodeIsInvisible

- **Address:** `0x1400C9244`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `bool MapMesh_NodeIsInvisible(void *mesh, unsigned node, unsigned value)`
- **Callers:** sub_140346728, sub_140346E7C, sub_140347764, sub_140347B8C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tests a mesh node's two invisibility thresholds against a value and says whether its primitive is skipped.

## Behavior

- V: needs mesh +294924 != -1 and node < 32. When the slot's first threshold (slot +4, from the RefinedBgMeshNodeInvisType row +8) is >= 0 it walks the static table qword_14114A4E8 (entries of three bytes plus one pad byte) and returns 1 when an entry has all three bytes <= the value.
- V: else when the second threshold (slot +6, from the row +0xA) is >= 0 and the value as a float is >= the float at g_CharaRenderer + 147516 it returns 1; else 0.
- V: the four users skip the node's primitive when it returns 1: sub_140346728, sub_140346E7C, sub_140347764, sub_140347B8C.
- ?: what the static three-byte table holds and what the renderer float at +147516 measures.

## State touched

- Reads: [MapMeshNodeSlot.invisible_threshold_1](../structs/MapMeshNodeSlot.md#invisible_threshold_1), [MapMeshNodeSlot.invisible_threshold_2](../structs/MapMeshNodeSlot.md#invisible_threshold_2)

## Open questions

None recorded.
