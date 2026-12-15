# AdditionalKerning_Load

- **Address:** `0x1403BA03C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 __fastcall AdditionalKerning_Load(AdditionalKerning *k)`
- **Callers:** resource callback (vtable slot 0x140720730; one data xref)
- **Callees:** sub_1403BA1BC (allocates both section buffers), Mem_Free, sub_140096190, resource reader vtable slot +48

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resource state machine of a .ker extra-kerning file: copies the 40-byte KEIF header, allocates and reads its two sections, points the record table at section 2 and frees section 1.

## Behavior

- V: the state word at object +84 is changed with atomic exchanges through values 1000..1006; the state at entry decides the step.
- V: state 1000: state becomes 1001, bit 8 of the flags word at object +92 is set (the value 256; reached as bts dword [object+92], 8), and the function calls the resource reader's vtable slot +48 with dest = object +112, size = 40, offset 0 to copy the file header; object +56 is set to object +112. A missing resource data pointer returns 2517106711.
- V: state 1001: calls sub_1403BA1BC, which allocates section1_size bytes (header +8 = object +120) at object +152 and section2_size bytes (header +12 = object +124) at object +160; the state machine then requests the section-1 read (object +120 bytes at file offset 40) and the section-2 read (object +124 bytes at file offset 40 + section1_size).
- V: the later states set the record pointer: when section2_size != 0, object +168 = object +160 if record_count (header +16 = object +128) != 0, else 0.
- V: the last state frees the section 1 buffer at +152 (section 1 is not used by the map build), sets state 5 and calls sub_140096190.
- V: object +112..+151 is the copy of the 40-byte file header; +120, +124 and +128 are its dwords at +8, +12 and +16.

## State touched

- Calls: [Mem_Free](Mem_Free.md)

## Notes

The name is ours (IDB: sub_1403BA03C until applied). Header fields +8/+12/+16 are section1 size, section2 size and record count (the format AdditionalKerningFile).

## Open questions

? what section 1 holds (allocated, read and freed at state 1006, never read by the map build); ? what sub_140096190 does after the load.
