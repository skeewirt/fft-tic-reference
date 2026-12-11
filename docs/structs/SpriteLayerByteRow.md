# SpriteLayerByteRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 1 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of SpriteLayerByteRows.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="row_a"></a>`0x0` | row_a | `uint8[24]` | I | byte stored in the piece-list object at +19 on the projectile path, indexed by the projectile kind (stock 0xC8 / 0xBC / 0xB0 / 0); columns 20..23 are never read |
| <a id="row_b"></a>`0x18` | row_b | `uint8[24]` | I | byte stored at +18, indexed by the status icon index (0x00, 0x10, 0x1E ... 0x8E steps); columns 20..23 are never read |
| <a id="row_c"></a>`0x30` | row_c | `uint8[24]` | I | byte stored at +19, indexed by the status icon index (plus 12 for icons 9 and 10 while the blink word is set); columns 20..23 are never read |

## Referenced by

- Described by tables: [SpriteLayerByteRows](../tables/SpriteLayerByteRows.md)

## Open questions

None recorded.
