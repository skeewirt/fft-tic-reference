# PackFile_OpenVariantPack

- **Address:** `0x140094D4C`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `void PackFile_OpenVariantPack(PackFile *pack)`
- **Callers:** PackFile_OpenStep
- **Callees:** sub_140029104, sub_140027300, ResourceHandle_ResolvedPath, sub_140073810, sub_140037CA4, Resource_AcquireHandle, StringHandle_Release

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the variant pack that belongs to a pack just opened.

## Behavior

- V: as PackFile_OpenLanguagePack, with the variant (0 or 1, from byte_142C81C79) put into the name (sub_140027300) instead of a language; no second name is tried. The handle goes to pack +288.

## State touched

- Calls: [ResourceHandle_ResolvedPath](ResourceHandle_ResolvedPath.md), [Resource_AcquireHandle](Resource_AcquireHandle.md), [StringHandle_Release](StringHandle_Release.md)

## Referenced by

- Called by: [PackFile_OpenStep](PackFile_OpenStep.md)

## Notes

The game ships no such pack.

## Open questions

? what the two variants are (I: a high and a low version of a file).
