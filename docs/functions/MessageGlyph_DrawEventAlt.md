# MessageGlyph_DrawEventAlt

- **Address:** `0x140395A64`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int MessageGlyph_DrawEventAlt(unsigned int glyph, unsigned char *dest, short *rect, char paletteShift)`
- **Callers:** event message text drawers
- **Callees:** MessageGlyph_Read2Alt, Glyph_GetAdvance

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Second event message glyph blitter: the same 10 x 14, 2-bit unpacking as MessageGlyph_DrawEvent through MessageGlyph_Read2Alt.

## Behavior

- V: sets g_BitReaderStreamB = qword_140D40988 + 35 * glyph and byte_142FF8FA6 = 1, then draws 14 rows of 5 packed bytes with the same nibble-phase handling and 4 * paletteShift colour offset as MessageGlyph_DrawEvent.
- V: returns (char)Glyph_GetAdvance(glyph).

## State touched

- Calls: [MessageGlyph_Read2Alt](MessageGlyph_Read2Alt.md), [Glyph_GetAdvance](Glyph_GetAdvance.md)

## Referenced by

- Reads file formats: [MessageFontFile](../formats/MessageFontFile.md)

## Notes

Read in full (591 bytes).

## Open questions

-
