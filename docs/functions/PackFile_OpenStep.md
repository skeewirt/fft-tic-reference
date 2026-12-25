# PackFile_OpenStep

- **Address:** `0x140093C30`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `int PackFile_OpenStep(PackFile *pack)`
- **Callers:** (virtual function of the pack file, table at 0x1406FF750)
- **Callees:** sub_140095FE4, sub_140026F1C, sub_140098684, sub_140096120, sub_140096190, PackFile_OpenLanguagePack, PackFile_OpenVariantPack, Mem_Alloc, Mem_Free

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One step of opening a pack: find the file, read its head, read its tables, mount it.

## Behavior

- V: a state machine on the dword +84: 0 or below its first cases opens the file, 2 reads 1,024 bytes, 4 checks the four letters 'PACK' and reads as much as the dword at +4 says, then the tables are taken and the pack becomes usable (3).
- V: when the file is not found and its name holds none of '.ja.' .. '.ko.', the language of the pack's key is put into the name and it is tried again; when that fails and the language is not English, the English name ('0004.en.pac') is tried.
- V: so a language pack that is missing is replaced by the English one.
- V: a pack found under its own name (byte +312 stays set) opens two more beside it once its tables are read: the pack of its language (PackFile_OpenLanguagePack, handle at +280) and the one of its variant (PackFile_OpenVariantPack, handle at +288). The state becomes usable (3) when both are loaded or absent.
- V: the game's list therefore names the twelve neutral packs only (`0000.pac` to `0011.pac`); `0004.en.pac` comes in with `0004.pac`.

## State touched

- Calls: [PackFile_OpenLanguagePack](PackFile_OpenLanguagePack.md), [PackFile_OpenVariantPack](PackFile_OpenVariantPack.md), [Mem_Alloc](Mem_Alloc.md), [Mem_Free](Mem_Free.md)

## Open questions

? the states' names.
