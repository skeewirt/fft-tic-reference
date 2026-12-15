# Technique_Create

- **Address:** `0x14039EB08`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `Technique *__fastcall Technique_Create(ShaderTechnique *technique, unsigned int slot)`
- **Callers:** SDFFontRenderer_PrepareTechnique, sub_1403ABB58 (five calls), sub_1403B7C34 (five calls), faith::Graphics::ModelResourceHandle_vfunc_21, sub_1403C5DC4
- **Callees:** Mem_Alloc, Technique_InitSlot, release through vtable slot +32

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Creates an 80-byte Technique selector object for one selector slot of a parsed .tec technique and initialises it from that slot's 32-byte record.

## Behavior

- V: allocates 80 bytes, installs the faith::Graphics::Technique vtable and a reference count of 1, clears +16..+72 and the dirty byte +76, then calls Technique_InitSlot(object, technique, slot).
- V: when the init fails it calls the object's vtable slot +32 (release) and returns 0; the selector object is never returned half-initialised.

## State touched

- Calls: [Mem_Alloc](Mem_Alloc.md), [Technique_InitSlot](Technique_InitSlot.md)

## Notes

The name is ours (IDB: sub_14039EB08 until applied). The type is faith::Graphics::Technique from RTTI; the object is a selector over one table in the parsed technique, not the technique file itself.

## Open questions

? why the object is called Technique when ShaderSelector_* uses it as the per-draw selector state (the RTTI name is the game's).
