# ShaderReflection_Init

- **Address:** `0x14003D694`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `char __fastcall ShaderReflection_Init(ShaderReflection *out, const void *descriptor, const unsigned char *bindings)`
- **Callers:** ShaderReflection_CacheGet
- **Callees:** Mem_Alloc, sub_14003D8A0 (register span), ShaderReflection_vfunc_7 (release)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills a ShaderReflection object from a 56-byte shader descriptor and its 4-byte binding records: copies the descriptor, copies the bindings and records the register span of each of the four binding groups.

## Behavior

- V: counts the bindings from descriptor +48: low nibble constant buffers, byte +49 textures, bits 16..20 samplers, bits 26..29 UAVs; the total is stored at object +96.
- V: allocates 4 x total bytes at object +112 and copies the binding records there; the descriptor's 56 bytes are copied verbatim to object +40..+95; object +20 is cleared.
- V: each group is decoded by sub_14003D8A0, which reads the register byte (the first byte of every 4-byte record) and returns two bytes: the smallest register and (largest - smallest + 1). The four pairs are stored at object +104, +106, +108 and +110 in group order constant buffers, textures, samplers, UAVs.
- V: an allocation failure runs the reflection's release vfunc and returns 0; success returns 1.

## State touched

- Calls: [Mem_Alloc](Mem_Alloc.md)

## Referenced by

- Called by: [ShaderReflection_CacheGet](ShaderReflection_CacheGet.md)

## Notes

The name is ours (IDB: sub_14003D694 until applied). The object is 120 bytes: vtable +0, reference count +12, descriptor +40..+95, total binding count +96, four register-span pairs +104..+111, binding copy pointer +112.

## Open questions

? what object +20 is (cleared here); ? whether the four register-span pairs are the root-signature ranges (their consumer was not read).
