# Glyph_GetAdvance

- **Address:** `0x140331E60`
- **Area:** [Data access](../areas/data.md)
- **Prototype:** `unsigned char Glyph_GetAdvance(int glyphIndex)`
- **Callers:** sub_140220710, sub_140220EA0, EventMessage_Task (two sites)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the pixel advance of a message glyph.

## Behavior

- V: the answer is byte [glyphIndex] of the glyph advance width table (0x140683C50, 2912 entries).
- V: for glyph indexes 2416..2447 that also pass a second test on the index (a row and column split of the index), the answer comes from the 32-byte exception table at 0x140683A28 instead.
- V (2026-12-05, the disassembly evaluated for every index): the second test builds a code word (index / 208 OR 0xD0) x 256 + the low byte of (index + 48 x (index / 208)) + 0x2480 and takes the exception table only when that word is 0x12 or less: true for the 19 indexes 2416..2434, so exception rows 19..31 are never read.
- V (seen live 2026-12-05, Enhanced): called 299 times from sub_140220EA0 (run by EventMessage_Task) during one summon's battle message: the Enhanced message text layout uses these widths.

## Referenced by

- Called by: [MessageGlyph_DrawEvent](MessageGlyph_DrawEvent.md), [MessageGlyph_DrawEventAlt](MessageGlyph_DrawEventAlt.md), [MessageGlyph_DrawScene](MessageGlyph_DrawScene.md)
- Reads tables: [GlyphAdvanceWidths](../tables/GlyphAdvanceWidths.md)

## Notes

Read in full (one small function). The main table is addressed relative to the image base, so its absolute address does not appear in the body.

## Open questions

?: what the exception glyphs are (all 32 have the advance 10).
