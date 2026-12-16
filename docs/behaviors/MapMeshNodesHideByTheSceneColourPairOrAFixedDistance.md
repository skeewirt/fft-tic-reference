# MapMeshNodesHideByTheSceneColourPairOrAFixedDistance

- **Kind:** observed behaviour
- **Scope:** engine (map mesh nodes)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [MapMesh_NodeIsInvisible](../functions/MapMesh_NodeIsInvisible.md), [MapMesh_InitNodeFlags](../functions/MapMesh_InitNodeFlags.md), [MapMeshNodeSlot](../structs/MapMeshNodeSlot.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A map mesh node can hide itself by two thresholds of its RefinedBgMeshNodeInvisType row: one is tested against the live two-colour scene background, the other against the fixed value 4096.

## Behavior

- V: scene_color_cutoff (row +8, a signed 16-bit value) is tested when it is not negative: for each of the two scene colours (qword_14114A4E8: colour 1 in bytes 0..2, colour 2 in bytes 4..6, pad bytes 3 and 7) the group (green, blue, pad) is compared with the value, and the node is hidden when all three bytes of one colour are at or below it.
- V: the pad bytes are 255 in the static image, so on untouched data the first test hides the node only at a value of 255 or more.
- V: render_distance_cutoff (row +0x0A) is tested when it is not negative: its value as a float is compared with the renderer float at +147516, which is a fixed 4096.0 written once by the initialiser (its only reader is MapMesh_NodeIsInvisible); at or above it the node is hidden.
- V: the callers (MapMesh_DrawTexturedTriangles at 0x140346A9B and MapMesh_DrawTexturedQuads at 0x140347207) skip the node's primitive when the answer is 1.

## Open questions

? whether the scene colour pair's pad bytes stay 0xFF after a colour write.
