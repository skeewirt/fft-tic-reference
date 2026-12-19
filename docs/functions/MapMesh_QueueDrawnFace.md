# MapMesh_QueueDrawnFace

- **Address:** `0x1400C9B90`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool MapMesh_QueueDrawnFace(void *mesh, void *bucket, int a3, void *record, int part)`
- **Callers:** MapMesh_DrawTexturedQuads, MapMesh_DrawTexturedTriangles, sub_140347764, sub_140347B8C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds a drawn map face to the mesh set's list for this frame (24 bytes: the bucket, a3, the part, the draw record); 0 when the frame has no list.

## Behavior

- V: the list is the pointer at mesh +6070664, its count the dword at +6070676; the entry is written at list + 24 x count and the count goes up by one.
- V: nothing tests the count against the list's room: SceneColourPair_WriteVertexColours allocates the list each frame with 393,216 bytes and writes 0x4000 (16,384 entries) as its size at +6070672, which no reader compares.
- V: after the frame's draws SceneColourPair_WriteVertexColours links the record of each entry whose part matches one listed at +6070680 into its bucket, then frees the list.

## Referenced by

- Observed behaviours: [MapModelStorageHoldsFourThousandFacesAKind](../behaviors/MapModelStorageHoldsFourThousandFacesAKind.md)

## Open questions

None recorded.
