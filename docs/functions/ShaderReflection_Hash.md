# ShaderReflection_Hash

- **Address:** `0x14008D3C8`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `unsigned int __fastcall ShaderReflection_Hash(const void *descriptor, const unsigned char *bindings)`
- **Callers:** ShaderReflection_CacheGet, sub_140088B60
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

FNV-1 hash of a 56-byte shader descriptor and the binding records that belong to it; the cache key that finds an existing ShaderReflection.

## Behavior

- V: starts at 0x811C9DC5 and, for every byte, hash = (hash * 0x01000193) XOR byte (the FNV-1 order: multiply before xor).
- V: hashes the descriptor's 56 bytes first, then 4 x count bytes of the binding list, where count = (descriptor[48] & 0xF) + descriptor[49] + (descriptor[50] & 0x1F): the constant-buffer, texture and sampler groups. The UAV group (bits 26..29) is not included in the hash, although the cache comparison uses it.
- V: the same hash is recomputed for every object already in the cache when the cache is pruned (sub_140088B60), so the key survives object movement.

## Referenced by

- Called by: [ShaderReflection_CacheGet](ShaderReflection_CacheGet.md)

## Notes

The name is ours (IDB: sub_14008D3C8 until applied). The hash is only a bucket key: ShaderReflection_CacheGet compares the full descriptor and binding list to resolve collisions.

## Open questions

? why the UAV group is left out of the hash.
