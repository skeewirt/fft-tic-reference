# MessageGlyph_Read2

- **Address:** `0x14039EA0C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `unsigned int MessageGlyph_Read2(int bitCount)`
- **Callers:** MessageGlyph_DrawEvent; other event message text drawers
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads bitCount bits (MSB first) from the message-glyph bit stream and advances the stream cursor.

## Behavior

- V: on the first call after byte_142FF8CFF is set, the bit position starts at 7 and the flag is cleared; otherwise it resumes at dword_140906B4C. The stream cursor is qword_143C5C938.
- V: for each requested bit it tests bit (1 << position) of the byte at the cursor, shifts that into the result from the top, decrements the position and moves to the next byte when it goes below 0 (position becomes 7). Writes the position back to dword_140906B4C and the byte cursor to qword_143C5C938.
- V: the message glyph blitters call it with 2 bits per pixel (MessageGlyph_DrawEvent) and Glyph_GetAdvance reads the separate advance table.

## Referenced by

- Called by: [MessageGlyph_DrawEvent](MessageGlyph_DrawEvent.md)

## Notes

Read in full (small function). The stream pointer is a global so the caller sets it to the glyph record before drawing.

## Open questions

-
