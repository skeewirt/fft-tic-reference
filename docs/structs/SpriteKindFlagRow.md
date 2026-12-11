# SpriteKindFlagRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 1 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of SpriteEffectKindFlags.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="flag"></a>`0x0` | flag | `uint8` | I | 1 for kinds 4, 5 and 20..28 (0 otherwise): the piece is recoloured when this byte differs from the draw call's colour argument (kinds 8, 9, 30 or a global switch) |

## Referenced by

- Described by tables: [SpriteEffectKindFlags](../tables/SpriteEffectKindFlags.md)

## Open questions

None recorded.
