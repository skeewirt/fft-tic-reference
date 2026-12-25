# ResourceHandle_ResolvedPath

- **Address:** `0x1400962FC`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `const char *ResourceHandle_ResolvedPath(ResourceHandle *h)`
- **Callers:** ResourceHandle_FinishLoad, PackFile_OpenLanguagePack, PackFile_OpenVariantPack and two others
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The path the reader resolved (+40, a string object whose text is at +8, heap pointer when its capacity +32 is 16 or more), else the requested path (+24), else an empty string.

## Behavior

- V: as the purpose says.

## Referenced by

- Called by: [PackFile_OpenLanguagePack](PackFile_OpenLanguagePack.md), [PackFile_OpenVariantPack](PackFile_OpenVariantPack.md), [ResourceHandle_FinishLoad](ResourceHandle_FinishLoad.md)

## Open questions

? the exact form of the resolved name of a localised nxd file (I: it carries the language token, FinishLoad looks for '.en.').
