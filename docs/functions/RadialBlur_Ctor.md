# RadialBlur_Ctor

- **Address:** `0x1403C55E4`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `__int64 __fastcall RadialBlur_Ctor(RadialBlur *blur, __int64 ownerList)`
- **Callers:** sub_1403A143C (post-process set-up)
- **Callees:** Resource_FindOrOpen, sub_1403A7B08, sub_140086F64, NameSlotTable_Lookup

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructor of the RadialBlur post-process object: installs its vtable, loads its shader technique and lookup texture, creates its 64-byte constant buffer and resolves the cConstant0, t0 and tLUT slots.

## Behavior

- V: sets the vtable faith::Graphics::PostProcess::RadialBlur, stores the owner list at +8, +16 = 1, allocator pointers at +24 / +96, a CRITICAL_SECTION at +56, clears the pointer fields and sets the three slot words at +160..+164 to -1.
- V: loads shader/RadialBlur.tec through Resource_FindOrOpen into +128 and registers the resource in ownerList with sub_1403A7B08.
- V: loads system/graphics/texture/radial_blur/radial_blur_lut.tex through Resource_FindOrOpen into +144 and registers it in ownerList with sub_1403A7B08.
- V: creates a 64-byte buffer with descriptor {64, 66563} through sub_140086F64 into +152.
- V: resolves slot ids with NameSlotTable_Lookup: cConstant0 from the constant-buffer table into +160; t0 and tLUT from the texture table into +162 and +164.

## State touched

- Calls: [Resource_FindOrOpen](Resource_FindOrOpen.md), [NameSlotTable_Lookup](NameSlotTable_Lookup.md)

## Referenced by

- Observed behaviours: [EngineTextureFiles](../behaviors/EngineTextureFiles.md)

## Notes

The name is ours (IDB: sub_1403C55E4 until applied). This is the only reader of radial_blur_lut.tex found by string xref; the texture is bound as tLUT of the radial-blur post pass (t0 is the source texture slot).

## Open questions

? the fields +32..+48, +104..+152 and the first +152 buffer role beyond their zeroing / creation; ? where the RadialBlur object's pass parameters are set.
