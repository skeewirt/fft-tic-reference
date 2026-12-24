# PackFile_OpenStep

- **Address:** `0x140093C30`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `int PackFile_OpenStep(PackFile *pack)`
- **Callers:** (virtual function of the pack file, table at 0x1406FF750)
- **Callees:** sub_140095FE4, sub_140026F1C, sub_140098684, sub_140096120, sub_140096190, sub_14009494C, sub_140094D4C, Mem_Alloc, Mem_Free

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One step of opening a pack: find the file, read its head, read its tables, mount it.

## Behavior

- V: a state machine on the dword +84: 0 or below its first cases opens the file, 2 reads 1,024 bytes, 4 checks the four letters 'PACK' and reads as much as the dword at +4 says, then the tables are taken and the pack becomes usable (3).
- V: when the file is not found and its name holds none of '.ja.' .. '.ko.', the language of the pack's key is put into the name and it is tried again; when that fails and the language is not English, the English name ('0004.en.pac') is tried.
- V: so a language pack that is missing is replaced by the English one.

## State touched

- Calls: [Mem_Alloc](Mem_Alloc.md), [Mem_Free](Mem_Free.md)

## Open questions

? the states' names.
