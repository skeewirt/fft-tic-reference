# tec

- **Kind:** file format
- **Extension:** `.tec`
- **Area:** [Graphics](../areas/graphics.md)
- **Read by:** [TecFile_Parse](../functions/TecFile_Parse.md), [UIRender_LoadShaders](../functions/UIRender_LoadShaders.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Shader technique file (for example uirender.tec): a 0x70-byte header, then one payload holding the selector, program-state, program, shader-index, descriptor, binding and string tables, the DXBC bytecode blobs and the default samplers. All header offsets are relative to the payload, which starts at file offset 0x70 (decoded from TecFile_Parse and checked on all nine files).

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="magic"></a>0x00 | magic | `u32` | V | 0x00434554 ('TEC' and a zero byte). |
| <a id="version"></a>0x04 | version | `u32` | V | 0x010E in every shipped file. The loader accepts a file whose low version byte is at least 0x0E and whose high version byte is odd. |
| <a id="selector table offset"></a>0x08 | selector table offset | `u32` | V | Offset of the selector records in the payload; 0 in every shipped file (0x70 in the file). |
| <a id="selector count"></a>0x0C | selector count | `u32` | V | Number of 32-byte selector records. |
| <a id="program-state table offset"></a>0x10 | program-state table offset | `u32` | V | Offset of the 64-byte program-state entries. |
| <a id="program-state count"></a>0x14 | program-state count | `u32` | V | Number of 64-byte program-state entries. |
| <a id="program table offset"></a>0x18 | program table offset | `u32` | V | Offset of the 8-byte program-table entries. |
| <a id="program table count"></a>0x1C | program table count | `u32` | V | Number of 8-byte program-table entries; equals the sum of the selector program counts. |
| <a id="program-slot table offset"></a>0x20 | program-slot table offset | `u32` | V | Offset of the array of 8-byte program object slots. |
| <a id="program-slot table count"></a>0x24 | program-slot table count | `u32` | V | Number of program object slots; equal to the program-record count in every shipped file. The file holds zeros there; the parser writes the created program objects into the array. |
| <a id="shader-index list offset"></a>0x28 | shader-index list offset | `u32` | V | Offset of the 4-byte shader-index list. |
| <a id="shader-index count"></a>0x2C | shader-index count | `u32` | V | Number of 4-byte entries in the shader-index list. |
| <a id="program-record table offset"></a>0x30 | program-record table offset | `u32` | V | Offset of the 16-byte program records (one per shader object to create). |
| <a id="program-record count"></a>0x34 | program-record count | `u32` | V | Number of 16-byte program records. |
| <a id="shader-instance table offset"></a>0x38 | shader-instance table offset | `u32` | V | Offset of the 4-byte shader-instance pairs (descriptor index, first binding record). |
| <a id="shader-instance count"></a>0x3C | shader-instance count | `u32` | V | Number of shader-instance pairs. |
| <a id="bytecode blob offset"></a>0x40 | bytecode blob offset | `u32` | V | Offset of the DXBC bytecode blob region; the program records give offsets relative to it. |
| <a id="bytecode blob size"></a>0x44 | bytecode blob size | `u32` | V | Bytes of the bytecode blob region; the payload ends after it (file size = 0x70 + offset + size in every shipped file). |
| <a id="string pool offset"></a>0x48 | string pool offset | `u32` | V | Offset of the NUL-terminated resource-name string pool. |
| <a id="string pool size"></a>0x4C | string pool size | `u32` | V | Bytes of the string pool, including the final terminator; the next table follows at the next 8-byte boundary. |
| <a id="shader-descriptor table offset"></a>0x50 | shader-descriptor table offset | `u32` | V | Offset of the 56-byte shader descriptors. |
| <a id="binding-record table offset"></a>0x54 | binding-record table offset | `u32` | V | Offset of the 4-byte binding records; (this offset - descriptor offset) is a multiple of 56 in every shipped file. |
| <a id="default sampler count"></a>0x58 | default sampler count | `u32` | V | Number of default sampler entries (name and word lists below). |
| <a id="default sampler name-list offset"></a>0x5C | default sampler name-list offset | `u32` | V | Offset of the count u16 string-pool offsets naming the technique's default samplers; the parser resolves each to a sampler slot id. |
| <a id="default sampler word-list offset"></a>0x60 | default sampler word-list offset | `u32` | V | Offset of the count u32 sampler state words. The parser exposes a pointer to the copied metadata at this offset; the words are the defaults copied into the render context's sampler slots before a draw. |
| <a id="resident metadata size"></a>0x64 | resident metadata size | `u32` | V | Bytes copied from the payload into the parser's owned buffer. It equals the shader-instance table offset in every shipped file (so the copy ends where the tables the technique keeps in memory end). |
| <a id="extra count"></a>0x68 | extra count | `u32` | V | 0 in every shipped file. The parser stores it in the technique object at +104 and never reads it; its meaning is unknown. |
| <a id="padding"></a>0x6C | padding | `u32` | V | 0 in every shipped file. |
| <a id="payload"></a>0x70 | payload | `byte[]` | V | Start of the payload; every header offset above is relative to this point and every table below is given by its payload offset. |
| <a id="selector record"></a>(selector record, 32 bytes) | selector record | `struct[32]` | V | +0 digit-size-list index (element index into the shader-index list where this selector's digit sizes start); +4 digit count; +8 and +12 reserved (0); +16 first program-state entry index; +20 program-table stride per permutation step; +24 first program-table entry index; +28 program-table entry count (the counts of all selectors sum to the program table count). |
| <a id="program-state entry"></a>(program-state entry, 64 bytes) | program-state entry | `struct[64]` | V | +0 copy mask (low 6 bits go to state flags +124; 0x40 copies +48 to state +112; 0x80 / 0x100 copy +40 into state +104; 0x200 copies +4 to state +120; bits 10..17 select the eight blend words at +8..+39); +4 render-state word; +8 eight blend words (+8, +12, ..., +36); +40 qword state word; +48 qword state word; +56 first shader slot; +57 shader count; +58 flags (low 2 bits; 3 selects a second shader set when the device mode is 2); +59..+63 padding (0). |
| <a id="program-table entry"></a>(program table entry, 8 bytes) | program-table entry | `struct[8]` | V | +0 element index into the shader-index list where this program's shader object indices start; +4 shader count (the same value as the program-state entry's byte +57). |
| <a id="program slot"></a>(program slot, 8 bytes) | program slot | `struct[8]` | V | 8-byte program object pointer slot; zero in the file and filled at load with the created shader program objects. |
| <a id="shader-index entry"></a>(shader index, 4 bytes) | shader-index entry | `u32` | V | Index into the shader object array (the shader-instance table). At each selector's digit-size-list index the first entries of its run are the digit sizes read by ShaderSelector_SetDigit; program-table entries then point at the runs of shader object indices. |
| <a id="program record"></a>(program record, 16 bytes) | program record | `struct[16]` | V | +0 bytecode offset from the blob start; +4 bytecode size; +8 shader-instance index (which reflection to build the program from); +12 stage kind (0 vertex, 1 pixel, 2 geometry, 3 hull, 4 domain, 5 compute); +13 backend selector (0 is never used, 1 the other backend, 2 Direct3D 12: the parser creates records whose byte equals (device mode == 2) + 1); +14..+15 padding (0). |
| <a id="shader-instance pair"></a>(shader instance, 4 bytes) | shader-instance pair | `struct[4]` | V | +0 u16 index into the 56-byte shader-descriptor table; +2 u16 index of the first binding record of this shader. |
| <a id="shader descriptor"></a>(shader descriptor, 56 bytes) | shader descriptor | `struct[56]` | V | +0 48-byte reflection key copied verbatim into the shader reflection object (not interpreted by the container parser); +48 binding counts packed in four fields: bits 0..3 constant buffers, byte +49 textures, bits 16..20 samplers, bits 26..29 UAVs; +52..+55 padding (0). The counts sum to the number of binding records from this shader's first binding index. |
| <a id="binding record"></a>(binding record, 4 bytes) | binding record | `struct[4]` | V | +0 register (byte); +1 resource class (0x00 constant buffer or sampler, 0x54 texture, 0x14 UAV); +2 u16 offset into the string pool naming the engine slot (for example a constant buffer, texture, sampler or uav). |
| <a id="string pool"></a>(string pool) | string pool | `char[]` | V | NUL-terminated names: constant buffers (cUIRender, cSDF, ...), textures (tTexture0, tTexture1), samplers (ccc_lln_sampler, g_Sampler, ...), uav, cCommon, cConstant0. |
| <a id="default sampler name and word lists"></a>(default sampler lists) | default sampler name and word lists | `u16[] + u32[]` | V | Names: default sampler count u16 string-pool offsets. Words: default sampler count u32 sampler state words (the sampler state encoding read by Sampler_DescFromWord). |
| <a id="bytecode blobs"></a>(bytecode blob) | bytecode blobs | `DXBC[]` | V | Complete DXBC shader containers placed back to back; program records give each one's offset and size. |

## Open questions

? the meaning of header +0x68 (always 0) and of the 48-byte reflection key at descriptor +0; ? what table selector record bytes +8 and +12 are for (always 0); ? the role of the program-state entry's flags byte +58 combined with the alternate shader set beyond the device-mode-2 path in ShaderProgram_ApplyState.
