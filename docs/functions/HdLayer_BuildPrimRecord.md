# HdLayer_BuildPrimRecord

- **Address:** `0x140417690`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void HdLayer_BuildPrimRecord(int kind, unsigned int flags, ..., Prim *prim)`
- **Callers:** HdQuad_CopyFromDrawQuad and 17 more (sub_14025B1C4 .. sub_14025F434)
- **Callees:** sub_1403CA7D0, HdLayer_ResolveQuadTexture, HdLayer_BindSheetTexture, sub_14041E70C, sub_14041A510

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the next 152-byte draw record from one primitive of the game's display list (sprites, effect pieces, flat polygons).

## Behavior

- V: flag bit 2 picks the textured form; record byte +1 gets flag 0x40 (untextured, drawn with shader 1000 by DrawList_Submit) on the untextured paths.
- V: the primitive's draw kind (prim +64, or +148 for the other primitive form) is copied into record +76 when it is 20..25; another path copies 2. Record +76 is the draw mode DrawList_Submit selects the shader by.
- V: node part: bit 0 of the node slot's flag word (loaded at 0x140417A8C and tested just after it) decides whether the node row is inspected; when set, the row byte +0x15 (0x140417AFC) selects command word 0 (non-zero) or 1 (zero) for a render command record of kind 7, and the chosen state is cached in qword_140906478; with the bit clear the fixed state-1 / command-1 path is taken.
- V: bit 1 of the slot flags (from the row byte +0x17) sends the primitive list to mesh +192 (0x140346C95..0x140346CA6 in MapMesh_DrawTexturedTriangles).
- V: the command emitted for the node byte is a 152-byte record of kind 7 (a sampler state change) whose 80-byte data block starts with a dword that is 1 for a zero node byte and 0 for a non-zero one (0x140417BC5); the record is submitted with DrawList_AppendPair (0x140417BC8) and DrawList_Submit hands it to DrawList_ApplyStateRecord, which turns that first dword into the sampler flag of texture slot 0: 0 (node byte set) = address modes U and V clamp, 1 = wrap (RefinedBgMeshNode clamp_texture).
- V: the same 0 / 1 is cached in qword_140906478, which other functions compare (HdLayer_FrameUpdate, HdQuad_CopyFromDrawQuad, HdLayer_BuildTextures, sub_14025CE60, sub_14025D00C, sub_14025EC68, sub_14025F1C8).

## State touched

- Calls: [HdLayer_ResolveQuadTexture](HdLayer_ResolveQuadTexture.md), [HdLayer_BindSheetTexture](HdLayer_BindSheetTexture.md)

## Referenced by

- Called by: [HdQuad_CopyFromDrawQuad](HdQuad_CopyFromDrawQuad.md)

## Notes

Name is ours (was sub_140417690).

## Open questions

? which of the two primitive forms the effect sprites of EffectNxd_SpriteKindA (+64) and EffectNxd_SpriteKindB (+52) reach.
