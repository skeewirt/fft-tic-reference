# MessageGlyph_DrawEvent

- **Address:** `0x14038F918`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int MessageGlyph_DrawEvent(int glyph, unsigned char *dest, short *rect, char paletteShift)`
- **Callers:** event message text drawers
- **Callees:** MessageGlyph_Read2, Glyph_GetAdvance

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one 10 x 14 message glyph from the font/font.bin glyph records into a 4-bit destination buffer through the 2-bit glyph reader, then returns the glyph's advance width.

## Behavior

- V: sets qword_143C5C938 = qword_140D40988 + 35 * glyph and byte_142FF8CFF = 1, so MessageGlyph_Read2 starts at the first bit of the 35-byte glyph record.
- V: the destination address for row i is dest + (i + rect[1]) * 2 * rect[2] + (rect[0] >> 1); each of 14 rows writes 5 bytes = 10 pixels. Each pixel is a 2-bit value read by MessageGlyph_Read2(2); a non-zero value gets 4 * paletteShift added, and two pixels are packed into one byte as low nibble | high nibble << 4.
- V: when rect[0] is even each row writes five whole bytes; when it is odd the first byte's low nibble is preserved (*p &= 0x0F) and the row's first pixel goes into its high nibble (the destination nibble phase).
- V: returns Glyph_GetAdvance(glyph) as the signed/unsigned char result.

## State touched

- Calls: [MessageGlyph_Read2](MessageGlyph_Read2.md), [Glyph_GetAdvance](Glyph_GetAdvance.md)

## Referenced by

- Reads file formats: [MessageFontFile](../formats/MessageFontFile.md)

## Notes

Read in full (450 bytes). The same 35-byte records are drawn by MessageGlyph_DrawEventAlt and MessageGlyph_DrawScene with a different bit reader and stream base.

## Open questions

?: the caller-owned rect fields beyond the address arithmetic (row offset, pitch and nibble phase).
