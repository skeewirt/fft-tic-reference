# EffectObjectFrameRecord

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One frame of EffectObjectFramePack.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="flags"></a>`0x0` | flags | `uint16` | V | bits 0xE0 go into the draw record word +30 (plus 8), bit 0x200 into bit 1 of its byte +15; the other bits are not read |
| <a id="unread"></a>`0x2` | unread | `uint16[3]` | V | not read by any code |
| <a id="u"></a>`0x8` | u | `uint8` | V | texture x |
| <a id="v"></a>`0x9` | v | `uint8` | V | texture y |
| <a id="width"></a>`0xA` | width | `int8` | V | rectangle width; the right edge is u + width as a byte, so a negative width mirrors the texture (frames 1 and 3: -32) |
| <a id="height"></a>`0xB` | height | `int8` | V | rectangle height; a negative height mirrors top to bottom (frames 2 and 3: -32) |
| <a id="corners"></a>`0xC` | corners | `int16[8]` | V | four corner points (x, y): top-left, top-right, bottom-left, bottom-right |

## Referenced by

- Described by tables: [EffectObjectFramePack](../tables/EffectObjectFramePack.md)

## Open questions

None recorded.
