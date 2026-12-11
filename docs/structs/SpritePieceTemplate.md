# SpritePieceTemplate

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the WorldMapSpritePieceTemplates table.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="flag_source_a"></a>`0x0` | flag_source_a | `uint32` | V | bits 6..9 become the low nibble of the piece's flag word (bit 7 is set with them) |
| <a id="flag_source_b"></a>`0x4` | flag_source_b | `uint32` | V | masked to 9 bits; its bit 8 becomes bit 0x10 of the piece's flag word |
| <a id="sheet_u"></a>`0x8` | sheet_u | `uint32` | V | the piece's u coordinate in the piece sheet (0, 32 ... 224 in stock); its low byte goes into the packed texture word |
| <a id="sheet_v"></a>`0xC` | sheet_v | `uint32` | V | only the low byte is read: the v coordinate, byte 0 of the packed texture word |
| <a id="width"></a>`0x10` | width | `uint32` | V | width of the piece (32 or 16 in stock); 0 marks an empty piece (flag word 0x200, nothing else written); advances the running x |
| <a id="height"></a>`0x14` | height | `uint32` | V | height of the piece (32 in stock); advances the running y after each set |

## Referenced by

- Described by tables: [SpritePieceTemplates](../tables/SpritePieceTemplates.md)

## Open questions

None recorded.
