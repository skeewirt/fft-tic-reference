# AdditionalKerning_AllocSections

- **Address:** `0x1403BA1BC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 __fastcall AdditionalKerning_AllocSections(AdditionalKerning *k)`
- **Callers:** AdditionalKerning_Load
- **Callees:** Mem_Alloc, sub_140026BD4 (error log helper)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Allocates the two section buffers of a .ker file from the copied header: section1_size bytes at object +152 and section2_size bytes at object +160.

## Behavior

- V: when the header dword at object +120 (section1 size) is non-zero, allocates that many bytes at object +152 using the engine allocator; allocation failure returns error 0x96080000 after logging.
- V: when the header dword at object +124 (section2 size) is non-zero, allocates that many bytes at object +160; allocation failure returns 0x96080000.
- V: a zero size leaves the corresponding pointer 0 and returns 0.

## State touched

- Calls: [Mem_Alloc](Mem_Alloc.md)

## Notes

The name is ours (IDB: sub_1403BA1BC until applied).

## Open questions

-
