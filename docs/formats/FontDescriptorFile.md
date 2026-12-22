# FontDescriptorFile

- **Kind:** file format
- **Extension:** `.fnt`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Read by:** [SDFFont_GetKerning](../functions/SDFFont_GetKerning.md), [SDFFont_GetAdvance](../functions/SDFFont_GetAdvance.md), [GUITextNode_PlaceGlyph](../functions/GUITextNode_PlaceGlyph.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

SDF UI font descriptor (system/graphics/font2/<name>.fnt in 0007.pac): a 0x40-byte metrics header, the atlas and kerning-resource paths, then one flat 65536-entry BMP code-point-to-glyph table, 32-byte glyph records and 12-byte kerning rows.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="magic"></a>0x00 | magic | `char[4]` | V | 'FNT ' (46 4E 54 20). |
| <a id="version_word"></a>0x04 | version_word | `uint32` | V | 0x0014FF04 in all 15 stock files; the meaning of the value is not decoded. |
| <a id="strings_area_size"></a>0x08 | strings_area_size | `uint32` | V | Bytes from 0x40 to the data start D (D - 0x40): the two path strings plus alignment padding. 96, 112, 128 or 144 in the stock files. |
| <a id="data_size"></a>0x0C | data_size | `uint32` | V | File size minus D: bytes from the data start to the end of the file. |
| <a id="square"></a>0x10 | square | `uint8` | V | Virtual atlas pixels per character square of 64 metric units: 96 in the Latin fonts, 80, 64 or 61 in the others. So a metric unit is square / 64 virtual pixels (half that in real ones), and the empty border's x0 on the space glyph is -(border / square) x 64 in every file. |
| <a id="border"></a>0x11 | border | `uint8` | V | Virtual pixels of the empty border around every glyph's ink: 32 in all 15 stock files (16 real pixels). |
| <a id="glyph_count"></a>0x12 | glyph_count | `uint16` | V | Number of 32-byte glyph records. |
| <a id="kern_row_count"></a>0x14 | kern_row_count | `uint32` | V | Number of 12-byte kerning rows. |
| <a id="line_height"></a>0x18 | line_height | `float32` | V | Line height in metric units (for example 79.0 for Bunyan Pro). |
| <a id="ascent"></a>0x1C | ascent | `float32` | V | Ascent in metric units (for example 63.0). |
| <a id="descent"></a>0x20 | descent | `float32` | V | Descent in metric units, negative (for example -17.0). |
| <a id="typo_ascent"></a>0x24 | typo_ascent | `float32` | ? | A second ascender-like float (64.19 on Bunyan Pro, -17.41 for the next); the role is not decoded (probably typographic ascent / descent). |
| <a id="typo_descent"></a>0x28 | typo_descent | `float32` | ? | A second descender-like float, negative; the role is not decoded. |
| <a id="reserved"></a>0x2C | reserved | `uint16` | V | 0 in all stock files. |
| <a id="virtual_width"></a>0x2E | virtual_width | `uint16` | V | Atlas width in virtual pixels (twice the real .tex atlas width in every stock font checked). |
| <a id="virtual_height"></a>0x30 | virtual_height | `uint16` | V | Atlas height in virtual pixels (twice the real atlas height in every stock font checked). |
| <a id="first_path_length"></a>0x32 | first_path_length | `uint16` | V | Length of the texture-path string including its NUL terminator (for example 49 for bunyanpro-regular). |
| <a id="reserved_zero"></a>0x34 | reserved_zero | `uint16[6]` | V | 12 zero bytes up to 0x40. |
| <a id="texture_path"></a>0x40 | texture_path | `char[]` | V | NUL-terminated path of the atlas .tex the font draws with, for example system\graphics\font2\FFTO_BunyanPro-Regular_font.tex. |
| <a id="kerning_path"></a>after texture_path | kerning_path | `char[]` | V | NUL-terminated path of the .ker resource named by first_path_length and the next zeros. |
| <a id="data_start"></a>D = align16(end of kerning_path + 1) | data_start | `byte[]` | V | Data start: the two strings are followed by zero padding to a 16-byte boundary. |
| <a id="codepoint_to_glyph"></a>D | codepoint_to_glyph | `uint16[65536]` | V | 0x20000 bytes: flat BMP code-point -> glyph id table, 0 = no glyph. Entries 0..0x1F hold control-character dummies (ids 1, 2, ...). Code points above U+FFFF are not addressable by this table. |
| <a id="glyph_record"></a>D + 0x20000 + 32*g | glyph_record | `struct[32]` | V | +0 u16 0; +2 u16 kern_row_count for this glyph as the left glyph; +4 u16 first kerning-row index (kern_row_count and +4 are 0 with no rows); +6 u16 0; +8 f32 x0 (quad left offset from the pen, negative includes the SDF pad); +12 f32 y0 (quad top from the baseline, y down); +16 f32 advance (pen advance); +20 f32 0 (y advance in the renderer; 0 in the stock files); +24 u16 atlas_x, atlas_y, atlas_w, atlas_h in virtual pixels (halve for real atlas pixels). |
| <a id="kerning_row"></a>D + 0x20000 + 32*glyph_count + 12*k | kerning_row | `struct[12]` | V | +0 u16 right_glyph_high (the larger glyph id); +2 u16 right_glyph_low (the smaller); +4 f32 x_kerning in metric units, negative = tighter; +8 f32 y_kerning (0 in every stock row checked). The two u16 values are an inclusive range of right-hand glyph ids after the left glyph that owns the row; in the stock files +0 is the last id and +2 the first (for example 90, 89, -2.8828 for Jura L -> v). |
| <a id="trailing_padding"></a>after kerning rows | trailing_padding | `byte[]` | V | 0 to 12 zero bytes; the file ends after the last kerning row plus this padding. |

## Behavior

- V (code): SDFFont_GetKerning reads the code-point table (font object +184), the left glyph's 32-byte record (+208 + 32*gid) and its kerning rows (+216 + 12*index): the left row count at +2 and first index at +4 select the rows binary-searched for the right glyph id; the hit supplies f32 x at +4 and f32 y at +8.
- V (code): SDFFont_GetAdvance returns advance * scale from glyph +16 and the y term from glyph +20; GUITextNode_PlaceGlyph uses glyph +8 / +12 for the quad offsets, +16 for the pen advance, and adds the kerning row's x / y to the glyph placement.
- V (data, all 15 stock files): magic and version_word are the same; strings_area_size = D - 0x40 and data_size = file size - D; glyph_count and kern_row_count fit before the trailing 0..12 zero bytes; virtual_width / virtual_height are twice the real atlas size in the six Latin fonts checked.
- V (all 15 stock files): a character square is 64 metric units; the square and border bytes at +0x10 give the space glyph's x0 exactly (Latin: 0.75 real atlas pixels a unit, FFTO BO-NOWStd-MB 0.5). I: the two header floats at 0x24 / 0x28 are probably typographic ascender / descender.
- V: the .ker resource named by kerning_path is an additional kerning table and is added to, not substituted for, the .fnt rows (format AdditionalKerningFile).

## Referenced by

- Observed behaviours: [EngineTextureFiles](../behaviors/EngineTextureFiles.md)

## Open questions

? the loader that copies the .fnt into memory (no FNT-magic immediate was found in the executable; the format was read from the files and the table readers); ? the meaning of version_word and the two floats at 0x24 / 0x28; ? whether code points above U+FFFF use a second table in the CJK fonts.
