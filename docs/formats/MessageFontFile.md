# MessageFontFile

- **Kind:** file format
- **Extension:** `font/font.bin`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Read by:** [MessageGlyph_DrawEvent](../functions/MessageGlyph_DrawEvent.md), [MessageGlyph_DrawEventAlt](../functions/MessageGlyph_DrawEventAlt.md), [MessageGlyph_DrawScene](../functions/MessageGlyph_DrawScene.md), [MessageGlyph_DrawDigits](../functions/MessageGlyph_DrawDigits.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Legacy event and scene message font: 2912 fixed 35-byte glyph records with no header. Each record is a 10 x 14 pixel bitmap at 2 bits per pixel, row-major and MSB-first; the glyph advance widths live in the separate executable table GlyphAdvanceWidths.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="glyph 0 record"></a>0 | glyph 0 record | `struct[35]` | V | The file starts directly with the first glyph record; there is no header. Record g starts at 35 * g. |
| <a id="glyph record"></a>35 * g | glyph record | `struct[35]` | V | 280 bits = 10 x 14 pixels at 2 bits per pixel: 14 rows of 10 pixel values, row-major, most-significant bit first inside every byte. Each pixel is a 2-bit colour value 0..3 (0 stays 0 when drawn; non-zero values are shifted by 4 x the caller's palette offset). One row is 20 bits (2.5 bytes); four consecutive pixels fill one byte high bits first. |
| <a id="record_count"></a>whole file | record_count | `record count` | V | 101,920 bytes = 2912 records of 35 bytes. The 2912 glyph ids match the 2912 advance rows of the GlyphAdvanceWidths table. |

## Behavior

- V (MessageGlyph_DrawEvent / _DrawEventAlt / _DrawScene): each glyph is drawn as 14 rows of 5 packed 4-bit destination bytes (10 pixels per row). The 2-bit source pixels are read MSB-first from the 35-byte record; each non-zero 2-bit value gets 4 x paletteShift added; pairs are packed into one destination byte as low nibble | high nibble << 4. An odd starting x (rect[0] & 1) keeps the low nibble of the first byte and writes the row's first pixel into its high nibble.
- V (MessageGlyph_DrawDigits): glyph ids 0..9 are the ASCII digits; glyph ids 2288..2297 are their Japanese full-width variants (offset +2288 used when the language code is 0). A negative number ends with a call for the record at +8295 (glyph 237).
- V (Glyph_GetAdvance and the GlyphAdvanceWidths table): the advance of glyph g is the byte at the executable table base + g (2912 rows), with 19 exceptions for glyph ids 2416..2434; the advance is not stored in font/font.bin.
- V (loading): the renderer initialisation reads font/font.bin into the fixed buffer unk_142FD35C0 only when its size is at most 101,920 bytes (exactly the file size); SceneTasks_Init and EventTasks_Init set qword_140D40988 and qword_141853BD0 to that buffer. The event and scene message drawers index it at + 35 * glyph.
- I: glyph ids 10..2287 and 2298..2911 are the rest of the event message character set; their character mapping was not decoded here.

## Open questions

? the full character-to-glyph mapping of the 2912 glyphs (only digits 0..9, 2288..2297 and 237 are mapped by the read code); ? whether pixel value 0 is exactly transparency in every drawer (it is left 0 by the blitters); ? who owns the palette values behind the 3 non-zero 2-bit values.
