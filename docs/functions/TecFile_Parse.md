# TecFile_Parse

- **Address:** `0x1403A33F0`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `char __fastcall TecFile_Parse(ShaderTechnique *tech, const unsigned char *file)`
- **Callers:** sub_1403BA95C (resource callback; V: single code caller)
- **Callees:** Mem_Alloc, Mem_Free, memmove, memset, NameSlotTable_Lookup, sub_14008D13C (ShaderReflection cache), sub_140086878 / sub_140086948 / sub_140086A18 / sub_140086ADC / sub_140086BA0 / sub_140086C64 (stage constructors), sub_14003ABD0 (release)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Parses a .tec shader technique file held in memory and fills a ShaderTechnique: the selector, program-state, program and shader-index tables, the shader reflections, one shader program object per matching program record, and the technique's default sampler slots.

## Behavior

- V: rejects a file whose first dword is not 0x00434554 ('TEC' and a zero byte), whose version low byte is below 0x0E, or whose version high byte is even. The first byte after the header is file + 0x70; every header offset is relative to that payload start.
- V: allocates a copy of the payload's first header[0x64] bytes and copies them. The tables the technique keeps after the resource buffer is freed point into this copy: the selector table (technique +24 = copy + header[0x08]), the 64-byte program-state table (+32 = copy + header[0x10]), the 8-byte program table (+40 = copy + header[0x18]), the program-slot array (+48 = copy + header[0x20]), the shader-index list (+56 = copy + header[0x28]), the default sampler name list (+64 = copy + header[0x5C]) and the default sampler word list (+72 = copy + header[0x60]).
- V: the shader-descriptor table, binding records, string pool, program records and bytecode blob are read in place from the resource buffer at the header offsets 0x50, 0x54, 0x48, 0x30 and 0x40; header[0x3C] is the shader-instance count and header[0x34] the program-record count.
- V: for every shader instance: descriptor = payload + header[0x50] + 56 * pair.first, bindings = payload + header[0x54] + 4 * pair.second. The descriptor's +48 dword gives four binding counts: low nibble constant buffers, byte +49 textures, bits 16..20 samplers, bits 26..29 UAVs. Each binding is read as {u8 register, u8 class, u16 string-pool offset}.
- V: each binding name is resolved with NameSlotTable_Lookup on the matching render-device table: constant buffers at g_RenderDevice +5056, textures at +5064, samplers at +5072; the UAV group stores 0 instead of a looked-up id. The resolved 4-byte records {register byte, class byte, u16 slot id} are passed with the 56-byte descriptor to sub_14008D13C, the shader-reflection cache at g_RenderDevice +5032, and the returned reflection object is kept in a temporary array indexed by the shader-instance index.
- V: for every 16-byte program record: +0 bytecode offset from the blob start, +4 bytecode size, +8 shader-instance index, +12 stage kind, +13 backend selector. The program is created only when the backend byte equals (g_RenderDevice byte +3464 == 2) + 1 (so 2 on the Direct3D 12 path, 1 on the other); records with 0 are never created.
- V: the stage kind selects the constructor: 0 VertexShader (sub_140086878), 1 PixelShader (sub_140086948), 2 GeometryShader (sub_140086A18), 3 HullShader (sub_140086ADC), 4 DomainShader (sub_140086BA0), 5 ComputeShader (sub_140086C64); each is called with the blob pointer + offset, the size, the reflection object and the constant 8, and the created object is stored in the program-slot array at the program record's index.
- V: a null reflection, a failed program object or an unknown stage kind ends the parse in the failure path. On failure it releases every created program object through vtable slot +32, frees the temporary reflection array and the metadata copy, and returns 0; on success it releases the temporary reflections (the programs keep their own references), keeps the program objects and the metadata copy, and returns 1.
- V: after the program records, the default sampler name list (header[0x58] u16 string-pool offsets) is resolved with the sampler NameSlotTable and written as u16 slot ids to technique +160 (the copy at header[0x5C]); technique +168 points at the u32 sampler-word list in the copy (header[0x60]).
- V: final technique fields: +0 = selector count (header[0x0C]), +4 = program-record count (header[0x34]), +8 = header[0x68], +12 = default sampler count (header[0x58]), +16 = the metadata copy pointer. The selector table pointers at +24..+56 are the seven tables listed above.
- V: the resource callback sub_1403BA95C calls it as TecFile_Parse(resource +96, resource->data), so the ShaderTechnique begins at +96 of the resource object; when the parse fails the callback frees the loaded resource data and reports an error result.

## State touched

- Calls: [Mem_Alloc](Mem_Alloc.md), [Mem_Free](Mem_Free.md), [NameSlotTable_Lookup](NameSlotTable_Lookup.md)

## Referenced by

- Called by: [TecResource_Load](TecResource_Load.md)
- Reads file formats: [tec](../formats/tec.md)

## Notes

The name is ours (IDB: sub_1403A33F0 until applied). The file layout is the reference format record 'tec': the header is 0x70 bytes and every header offset is payload-relative. The selector and program tables are consumed by ShaderSelector_Apply / ShaderSelector_SetDigit and ShaderProgram_ApplyState (see their sheets); this function only builds the objects and tables. The definitions of the shader stages are the faith::Graphics::VertexShader / PixelShader / GeometryShader / HullShader / DomainShader / ComputeShader vtables.

## Open questions

? the meaning of header[0x68] (0 in every shipped file; stored at technique +8, never read); ? the 48-byte reflection key at descriptor +0 (copied into the reflection object but not interpreted by this parser); ? the reserved dwords in a selector record (+8, +12) and the program record padding (+14, +15), all 0 in the shipped files; ? why the program-slot count equals the program-record count in every shipped file.
