# Gfx_ScaleVertexColour

- **Address:** `0x140257A08`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `__int64 Gfx_ScaleVertexColour(uint8_t r, uint8_t g, uint8_t b, uint8_t a, int factor)`
- **Callers:** HdQuad_CopyFromDrawQuad, sub_14025D99C, sub_14025DA20, sub_14025DB10, sub_14025E048, sub_14025E140, sub_14025E274, sub_14025E2E4, sub_14025E358, sub_14025E3CC, sub_14025E440, sub_14025E4B4, sub_14025F24C, sub_14025F434
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Multiplies a vertex colour by a factor and splits off what does not fit in a byte.

## Behavior

- V: each of r, g, b is min(channel x factor, 255); they are packed with a in the top byte, stored in dword_14090646C and returned.
- V: for a channel that was above 0x80 and overflowed, the excess over 255 goes to the same byte of dword_1411A376C.
- V: with byte_1411A3760 set the colour is 0xFFFFFFFF and the excess 0.
- V: the factor its callers pass is dword_1411A3768, set to 2 at 0x1402602BC (sub_140260284); sub_14025B1C4 also writes it.

## Notes

Was sub_140257A08.

## Open questions

None recorded.
