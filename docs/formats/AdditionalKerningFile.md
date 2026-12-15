# AdditionalKerningFile

- **Kind:** file format
- **Extension:** `.ker`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Read by:** [AdditionalKerning_Lookup](../functions/AdditionalKerning_Lookup.md), [SDFFont_GetKerning](../functions/SDFFont_GetKerning.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The extra-kerning resource named by a .fnt descriptor: a 40-byte KEIF header with two section sizes and a record count, followed by the two sections. Section 2 holds 24-byte kerning records keyed by a pair of UTF-8 characters; every retail file is 40 bytes with both sections empty.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="magic"></a>0x00 | magic | `char[4]` | V | 'KEIF' (4B 45 49 46). |
| <a id="version_word"></a>0x04 | version_word | `uint32` | V | 0x0000FF01 (bytes 01 FF 00 00) in all 15 stock files. |
| <a id="section1_size"></a>0x08 | section1_size | `uint32` | V | Bytes of section 1 after the header; 0 in every stock file. The loader allocates a buffer of this size and reads section 1 at file offset 40. |
| <a id="section2_size"></a>0x0C | section2_size | `uint32` | V | Bytes of section 2 after section 1; 0 in every stock file. The loader allocates a buffer of this size and reads section 2 at file offset 40 + section1_size. |
| <a id="record_count"></a>0x10 | record_count | `uint32` | V | Number of 24-byte records used from section 2 (also the size of the map built from it); 0 in every stock file. |
| <a id="reserved"></a>0x14 | reserved | `uint32[5]` | V | 20 zero bytes up to the 40-byte header end. |
| <a id="section1"></a>0x28 | section1 | `byte[section1_size]` | V | First section, read to a separate buffer and freed after loading in the path read; not used by the map build. Empty in every stock file, so its purpose is unknown. |
| <a id="section2"></a>0x28 + section1_size | section2 | `byte[section2_size]` | V | Second section: the first record_count x 24 bytes are kerning records (the rest of the section is not read by the map build). Empty in every stock file. |
| <a id="left_char"></a>record +0 | left_char | `uint32` | V | UTF-8 encoded left character in 4 bytes (decoded by Utf8_DecodeUnit), then mapped through the .fnt code-point table to a left glyph id. |
| <a id="right_char"></a>record +4 | right_char | `uint32` | V | UTF-8 encoded right character in 4 bytes, mapped to a right glyph id. |
| <a id="x_kerning"></a>record +8 | x_kerning | `float32` | V | Extra horizontal kerning, added to the .fnt row value. |
| <a id="y_kerning"></a>record +12 | y_kerning | `float32` | V | Extra vertical kerning, added to the .fnt row value. |
| <a id="unused"></a>record +16 | unused | `uint64` | V | 8 bytes copied for a record but not used by the map build. |

## Behavior

- V (code, sub_1403BA03C): the resource loader copies the first 40 bytes into its object, allocates section 1 and section 2 from header +8 / +12, reads section 1 at offset 40 and section 2 at 40 + section1_size; the record count at +16 sizes the table; section 1 is freed after loading and only section 2 is kept.
- V (code, sub_1403BA3A4): the map builder reads record_count records of 24 bytes: left and right chars are UTF-8 decoded and mapped through the font's code-point table to glyph ids; key = (left_gid << 16) | right_gid; x and y are stored as floats; the trailing 8 bytes are unused.
- V (code, AdditionalKerning_Lookup): the resulting std::map is searched by key (left_gid << 16) | right_gid; a hit adds its x / y to the .fnt kerning row's x / y; a miss contributes 0.
- V (data, all 15 stock .ker files in 0007.pac): each file is 40 bytes with magic 'KEIF', version_word 0x0000FF01 and zeros for section1_size, section2_size, record_count and the reserved bytes; both tables are empty in the retail data, so only the .fnt kerning rows ever fire.

## Open questions

? what section 1 holds (the loader reads it and frees it without using it in the map path; empty in every stock file); ? whether section2_size always equals 24 x record_count; ? the meaning of version_word.
