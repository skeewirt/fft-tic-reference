# MessageGlyph_Read2Alt

- **Address:** `0x14039EA84`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `unsigned int MessageGlyph_Read2Alt(int bitCount)`
- **Callers:** MessageGlyph_DrawEventAlt; other scene message text drawers
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Second message-glyph bit reader, identical to MessageGlyph_Read2 but over the scene-task stream pointer and state.

## Behavior

- V: same MSB-first bit loop as MessageGlyph_Read2; its first-call flag is byte_142FF8FA6, bit position dword_140906B50 and byte cursor g_BitReaderStreamB.
- V: used by MessageGlyph_DrawEventAlt with 2 bits per pixel.

## Referenced by

- Called by: [MessageGlyph_DrawEventAlt](MessageGlyph_DrawEventAlt.md)

## Notes

Read in full (small function).

## Open questions

-
