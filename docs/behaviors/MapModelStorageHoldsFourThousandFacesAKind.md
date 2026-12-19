# MapModelStorageHoldsFourThousandFacesAKind

- **Kind:** observed behaviour
- **Scope:** engine (battle map size)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapMesh_Load](../functions/MapMesh_Load.md), [MapMesh_DrawTexturedQuads](../functions/MapMesh_DrawTexturedQuads.md), [MapMesh_DrawTexturedTriangles](../functions/MapMesh_DrawTexturedTriangles.md), [MapMesh_SetFaceWords](../functions/MapMesh_SetFaceWords.md), [MapFace_DepthStep](../functions/MapFace_DepthStep.md), [MapFace_BucketFromDepth](../functions/MapFace_BucketFromDepth.md), [MapMesh_QueueDrawnFace](../functions/MapMesh_QueueDrawnFace.md), [DrawFrame_Flip](../functions/DrawFrame_Flip.md), [DrawFrames_Init](../functions/DrawFrames_Init.md), [SceneColourPair_WriteVertexColours](../functions/SceneColourPair_WriteVertexColours.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every store of the battle map's model in memory has room for 4,096 faces of each kind (textured quads, textured triangles, plain quads, plain triangles), the faces of all its layers together; a layer's group of the mesh set holds 4,096 corners of each kind.

## Behavior

- V: the mesh set (the pointer at g_CharaRenderer +148080) holds from +0 the s16 draw-order offsets of the polygon rows, 2 bytes x 4,096 faces x 4 kinds x 9 layers (0x48000 bytes; MapFace_DepthStep reads them at +2 x (face + layer x 16,384) + kind x 0x2000); the map id at +294924; nine groups of 607,784 bytes from +294936, each with 32 part names, its counts, and per corner a part byte, a 16-byte position, an 8-byte normal and a 32-byte link, room for 4,096 corners of each kind; the group count at +5,764,992, 32 node entries of 36 bytes from +5,764,996, the texture point count at +5,839,880 and 8,192 points of 28 bytes after it, the node rows at +6,069,264.
- V: MapMesh_Load copies each group's counts and arrays from the file as they come: no count is compared with the room; the only test is the file's size, at most 7,534,452 bytes.
- V: the per-face records of all layers lie in fixed arrays from 0x140D8ECC0 to 0x1411A3740: textured quads 32 bytes at 0x141183740 and 32 more at 0x140D8ECC0, textured triangles 24 bytes at 0x14116B740, plain quads 32 bytes at 0x14114B740; SceneColourPair_WriteVertexColours gives each draw the first face of the layer (32 x the layer's start).
- V: the frame's draw records follow the same count: 144 bytes a textured triangle and 184 a textured quad, 4,096 of each, in two static frames (DrawFrames_Init, DrawFrame_Flip); the bucket each drawn face took is kept in word_143D12120 (triangles) and word_143D14120 (quads), 4,096 words each; the map's two draw lists are bit sets of 4,096 bits (0x142FF84A0, with 0x142FF86B0 and 0x142FF88C0 per frame).
- V: a face drawn this frame (after the off-screen cull) is also put on the mesh set's list for the frame, 16,384 entries, with no test of its room (MapMesh_QueueDrawnFace).
- V: the draw order has 384 buckets; a face's bucket comes from its depth measure (MapFace_BucketFromDepth: the measure / 4, between 12 and 380). Faces off screen are culled before they get one.
- V (seen live 2026-12-18, a 28 x 28 map, both zooms): the faces drawn took buckets 145 to 229.
- V: HdLayer_FrameUpdate walks the frame's ordering table into a per-frame stream of 0x200000 units (sub_14025B1C4), testing the room before each record.

## Open questions

None recorded.
