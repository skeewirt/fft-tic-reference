# SpriteRect

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A 12-byte rect used by the unit status panels and many other windows: texture rectangle and offset from the panel origin, placed by sub_140242AFC.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="tex_u"></a>`0x0` | tex_u | `int16` | V | Below 0: leave the primitive's texture coordinates and only move it; otherwise the low byte is u (+ 4 x texBase[0] for a sprite primitive). |
| <a id="tex_v"></a>`0x2` | tex_v | `int16` | V | Low byte is v (+ texBase[2]). |
| <a id="width"></a>`0x4` | width | `int16` | V | Width. |
| <a id="height"></a>`0x6` | height | `int16` | V | Height. |
| <a id="x"></a>`0x8` | x | `int16` | V | Offset from the panel origin x. |
| <a id="y"></a>`0xA` | y | `int16` | V | Offset from the panel origin y. |

## Behavior

- V: placed by sub_140242AFC (40 callers).

## Referenced by

- Observed behaviours: [UnitPanelBlocksAreRewritten](../behaviors/UnitPanelBlocksAreRewritten.md)
- Read by: [sub_140242AFC](../functions/sub_140242AFC.md)

## Open questions

None recorded.
