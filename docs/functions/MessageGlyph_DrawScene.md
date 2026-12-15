# MessageGlyph_DrawScene

- **Address:** `0x14031E50C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int MessageGlyph_DrawScene(unsigned int glyph, unsigned char *dest, short *rect, char paletteShift)`
- **Callers:** scene message text drawers
- **Callees:** BitReader_ReadBits, Glyph_GetAdvance

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Scene-task message glyph blitter: the same 10 x 14, 2-bit unpacking as the event blitters, reading from the scene-task font base and BitReader_ReadBits.

## Behavior

- V: sets g_BitReaderStream = qword_141853BD0 + 35 * glyph and byte_142FF3CA6 = 1; draws 14 rows of 5 packed bytes with the same nibble-phase handling and paletteShift offset.
- V: returns (char)Glyph_GetAdvance(glyph).

## State touched

- Calls: [BitReader_ReadBits](BitReader_ReadBits.md), [Glyph_GetAdvance](Glyph_GetAdvance.md)

## Referenced by

- Reads file formats: [MessageFontFile](../formats/MessageFontFile.md)

## Notes

Read in full (450 bytes). qword_141853BD0 is set to the same 101920-byte font buffer by EventTasks_Init as qword_140D40988 is set by SceneTasks_Init.

## Open questions

-
