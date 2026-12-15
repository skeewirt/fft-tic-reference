# AdditionalKerning_Build

- **Address:** `0x1403BA3A4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char __fastcall AdditionalKerning_Build(AdditionalKerning *k)`
- **Callers:** AdditionalKerning_Lookup
- **Callees:** Utf8_DecodeUnit, std::_Tree_val::_Insert_node, allocator vtable +16 / +24

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the .ker kerning std::map from the 24-byte records of section 2: each record's two UTF-8 characters become glyph ids through the owning font's code-point table, keyed by (leftGid << 16) | rightGid, with the record's x and y floats as the value.

## Behavior

- V: first clears the std::map at object +200 (head at +208), freeing each node through the allocator at object +200.
- V: if object +176 (the owning font object) is null, returns 0; otherwise loops record_count (object +128) times over the 24-byte records at object +168 (the section 2 pointer set by the loader).
- V: record +0 and +4 are 4-byte UTF-8 characters decoded by Utf8_DecodeUnit; each code point is looked up in the font's code-point-to-glyph table at *(font +184) (u16 per code point). Key = leftGid << 16 | rightGid.
- V: record +8 (x) and +12 (y) are two floats; record +16 (8 bytes) is not used by the map build.
- V: inserts or updates the map node: key at node +28, x float at node +36 and y float at node +40 (as read by AdditionalKerning_Lookup). Returns 1 when done.

## State touched

- Calls: [Utf8_DecodeUnit](Utf8_DecodeUnit.md)

## Notes

The name is ours (IDB: sub_1403BA3A4 until applied). The shipped .ker files have record_count 0, so the map stays empty in retail data.

## Open questions

? the 8 bytes at record +16 (copied but not read by the build).
