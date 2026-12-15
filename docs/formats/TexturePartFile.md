# TexturePartFile

- **Kind:** file format
- **Extension:** `.utexpt`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Read by:** [GUIFontSlotGroup_OnPartTableLoaded](../functions/GUIFontSlotGroup_OnPartTableLoaded.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The part file that names the texture a UI atlas part shows and gives each part's rectangle (ui/ffto/<screen>/textureparts/<name>.utexpt). A 12-byte header, one 20-byte record per part, then the NUL-terminated texture path and part names.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="texture_path_offset"></a>+0 | texture_path_offset | `uint32` | V | Absolute file offset of the NUL-terminated texture path. |
| <a id="part_table_offset"></a>+4 | part_table_offset | `uint32` | V | File offset of the first 20-byte part record; 0x0C in every stock file read. |
| <a id="part_count"></a>+8 | part_count | `uint32` | V | Number of 20-byte records. |
| <a id="name_offset"></a>record +0 | name_offset | `uint32` | V | Offset from the start of this record to the NUL-terminated part name. |
| <a id="x0"></a>record +4 | x0 | `int32` | V | Left edge of the part in texture pixels. |
| <a id="y0"></a>record +8 | y0 | `int32` | V | Top edge of the part. |
| <a id="x1"></a>record +12 | x1 | `int32` | V | Right edge, exclusive: the part's width is x1 - x0. |
| <a id="y1"></a>record +16 | y1 | `int32` | V | Bottom edge, exclusive: the part's height is y1 - y0. |
| <a id="whole-texture part"></a>record 0 | whole-texture part | `record` | V | Record 0 is the whole texture: rectangle (0, 0, texture width, texture height), named TexturePart in every stock file read. |
| <a id="texture_path"></a>string area | texture_path | `char[]` | V | The texture path at texture_path_offset, for example ui/ffto/icon/job/texture/j_003_uitx.tex. |
| <a id="part_names"></a>string area | part_names | `char[]` | V | NUL-terminated part names after the path; a record's name_offset points at its own name. Names are labels (TexturePart, Eye00, ec_012, ...), not required to be in record order. |
| <a id="empty rectangle"></a>record +4..+16 | empty rectangle | `four int32` | V | A record may have zero area (x0 == x1 or y0 == y1). Stock examples are MyCard01..03 in the unit card atlas and RegularStand in the unit atlas; the loader copies those rectangles like any other. |

## Behavior

- V: the game's loader (GUIFontSlotGroup_OnPartTableLoaded) reads +0 (path offset), +4 (part-table offset) and +8 (part count); it copies the four ints at record +4..+16 into the slot group's rectangle vector as (x0, y0, x1, y1). It ignores the record's name offset.
- V: record 0's rectangle equals the texture size in the stock files checked (48 x 48 job icon, 96 x 192 item detail, 520 x 388 face, 152 x 72 config atlas, 240 x 280 equip-category atlas, 320 x 368 unit atlas), so x1 / y1 are exclusive edges.
- V (data, 21 stock files / 166 parts): part_table_offset is 12 in every file, every name offset resolves to a printable NUL-terminated name, and the file ends directly after the last name.

## Notes

V (header of the stock ei_001 part file): the dword at +0 is 0x20 and the texture path starts at +0x20. V: the dword at +0x0C is the offset of the part-name string relative to +0x0C: 0x44 in ei_001, so the string starts at 0x50; 0x48 in ei_s_123, whose longer equip_item_s path pushes the name four bytes further. V: both files hold one part (count 1 at +0x08), are 0x5C and 0x60 bytes long, and name the literal TexturePart. V: the same header values repeat across the six ei_000..ei_005 files and the four ei_s_120..ei_s_123 files read.

## Open questions

? whether any game code reads the part names (the loader read only the rectangles); ? whether part_table_offset can differ from 12; ? whether zero-area records are deliberate hidden parts or placeholders.
