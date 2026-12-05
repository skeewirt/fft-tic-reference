# Float_ToHalf

- **Address:** `0x14002931C`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `uint16_t *Float_ToHalf(uint16_t *out, float value)`
- **Callers:** RenderState_SetDepthBias, UIRender_ApplyDrawState, sub_1400637C4, sub_1400644AC, sub_140085E18
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Converts a 32-bit float into a 16-bit (half) float.

## Behavior

- V: 0 stays 0 and -0 becomes 0x8000; exponent 255 (infinity or NaN) keeps a set mantissa as 0x200; the exponent is rebased by 112 and the mantissa shortened by 13 bits; values too large saturate the exponent to 31, values too small become subnormal or 0; the sign is bit 15.

## Referenced by

- Called by: [RenderState_SetDepthBias](RenderState_SetDepthBias.md)

## Notes

Name is ours (was sub_14002931C).

## Open questions

None recorded.
