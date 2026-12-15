# ShaderReflection_CacheGet

- **Address:** `0x14008D13C`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `ShaderReflection *__fastcall ShaderReflection_CacheGet(ShaderReflectionCache *cache, const void *descriptor, const unsigned char *bindings)`
- **Callers:** sub_14004231C, sub_1400423E0, sub_1400424DC, sub_1400425D8, sub_1400426B0, sub_140042788, sub_140042874, sub_140042960, sub_140042A24, sub_140042B38, sub_140042C68, sub_140042D54, sub_140085E18, sub_14009C1F8 (two calls), TecFile_Parse, CEGL2_SHADER_vfunc_3 (two calls)
- **Callees:** EnterCriticalSection, LeaveCriticalSection, ShaderReflection_Hash, ShaderReflection_Init, Mem_Alloc, std::_Tree_val::_Insert_node, sub_14003ABD0 / sub_14003AC4C (reference handling), sub_14008F358 (map insert)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the ShaderReflection for a 56-byte shader descriptor and its binding list, from a hash map cache, creating and inserting it on the first request.

## Behavior

- V: enters the critical section at cache +8, computes ShaderReflection_Hash(descriptor, bindings) and searches the std::map whose head is at cache +56; each node stores the hash at +28 and an index at +32 into the pointer array at cache +80.
- V: a candidate is accepted only when memcmp(candidate +40, descriptor, 56) == 0 and memcmp(candidate +112, bindings, 4 x candidate +96) == 0, so hash collisions are resolved on the full descriptor and binding list.
- V: on a hit it increments the object's reference count at +12 and returns it.
- V: on a miss it allocates 120 bytes, installs the ShaderReflection vtable and a reference count of 1, calls ShaderReflection_Init, stores the object in the cache array (cache +80/+88/+96) and inserts {hash, index} into the map, releases the local reference and returns the object.
- V: an allocation or init failure releases the object, leaves the cache unchanged and returns 0.
- V: the callers load cache as g_RenderDevice +5032. The cache also holds a second map at +48 pruned by sub_140088B60.

## State touched

- Calls: [ShaderReflection_Hash](ShaderReflection_Hash.md), [ShaderReflection_Init](ShaderReflection_Init.md), [Mem_Alloc](Mem_Alloc.md)

## Notes

The name is ours (IDB: sub_14008D13C until applied). The cache object is the shader-reflection manager at g_RenderDevice +5032; the index stored in the map is the object's slot in the array at +80. The object at +96 is the total binding count; +112 the binding copy.

## Open questions

? what the second map at cache +48 holds (pruned by sub_140088B60 but not read here); ? the eviction policy beyond the reference-count sweep in sub_140088B60.
