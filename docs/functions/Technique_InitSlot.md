# Technique_InitSlot

- **Address:** `0x14039EBC4`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `char __fastcall Technique_InitSlot(Technique *sel, ShaderTechnique *technique, unsigned int slot)`
- **Callers:** Technique_Create
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds a Technique selector object to one 32-byte selector record of a parsed .tec technique and caches the six table pointers the selector applies.

## Behavior

- V: refuses (returns 0) when technique is null or the dword at technique +84 is not 1; on success increments technique +12 and stores technique at sel +16.
- V: entry = technique +120 + 32 x slot (the selector table). sel +28 = entry +4 (digit count); sel +24 = 0 (permutation index); sel +32 = *(technique +152) + 4 x entry +0 (digit-size run); sel +40 = *(technique +144) (program objects); sel +48 = *(technique +128) + (entry +16 << 6) (first 64-byte program state); sel +64 = *(technique +152) (shader-index list); sel +72 = slot; sel +76 = 1 (dirty).
- V: the first ShaderSelector_Apply after this recomputes sel +56 = *(technique +136) + 8 x (entry +24 + permutation x entry +20) and clears the dirty byte.

## Referenced by

- Called by: [Technique_Create](Technique_Create.md)

## Notes

The name is ours (IDB: sub_14039EBC4 until applied). This function is the direct proof of the selector record fields: +0 digit-list index, +4 digit count, +16 program-state base, +20 program-table stride, +24 program-table base; entry +28 is read by nobody here.

## Open questions

? what the dword at technique +84 is (1 is required; it is outside the parser's written fields).
