# MessageGlyph_DrawDigits

- **Address:** `0x1403619DC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `short MessageGlyph_DrawDigits(int value, unsigned char digits, void *dest, short *pen)`
- **Callers:** event message number rendering
- **Callees:** sub_140380704

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a decimal number in the message font, digit by digit, advancing the pen and returning the pen update.

## Behavior

- V: the glyph record for a digit is qword_141853BD0 + 35 * digit when the language is not Japanese (or g_LanguageInfo is absent); when the language code is 0 it is qword_141853BD0 + 35 * (digit + 2288). Each digit calls sub_140380704(record, dest, pen, 0).
- V: the pen's x word at *pen is advanced by the language's digit step (10 for language code absent/Japanese, 6 for other languages), and a negative value calls the same drawer with the record at +8295 (glyph 237).

## Referenced by

- Reads file formats: [MessageFontFile](../formats/MessageFontFile.md)

## Notes

Read in full (396 bytes). Shows that glyph ids 0..9 and 2288..2297 are the ASCII and Japanese full-width digits; the rest of the 2912 glyph ids are not mapped by character in this function.

## Open questions

?: the full character-to-glyph mapping of the 2912 message glyphs.
