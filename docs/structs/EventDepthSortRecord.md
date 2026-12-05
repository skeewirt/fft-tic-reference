# EventDepthSortRecord

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One record of the first part of the HD character renderer's per-slot block (16 records, indexed by drawing slot): the screen box in which a character's sprite gets a depth bias while an event runs. CharaRender_LoadMapLights writes them from the EventCharaDraw rows of the loaded event; UnitSprite_DepthSort reads them.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="x_min"></a>`0x0` | x_min | `uint32` | V | Lowest x of the box, map units (28 per tile); the row's +0x8 widened unsigned. |
| <a id="x_max"></a>`0x4` | x_max | `uint32` | V | Highest x of the box; the row's +0xA widened unsigned (the stock value -1 becomes 65535, so the box reaches the map's end). |
| <a id="y_min"></a>`0x8` | y_min | `uint32` | V | Lowest y of the box; the row's +0xC widened unsigned. |
| <a id="y_max"></a>`0xC` | y_max | `uint32` | V | Highest y of the box; the row's +0xE widened unsigned. |
| <a id="depth_bias"></a>`0x10` | depth_bias | `int32` | V | Added to the sprite's depth key (scene object +0x138) when the snapped position lies inside the box; the row's +0x10 sign-extended; a zero bias is never applied. |

## Behavior

- V: UnitSprite_DepthSort tests dword 4 non-zero, position word 0 within dwords 0..1 and word 2 within dwords 2..3, then adds dword 4 to the key (0x14026DE4A..0x14026DE76).
- V: CharaRender_LoadMapLights writes the record at block + 20 x slot from the five values of an EventCharaDraw row.

## Referenced by

- Read by: [UnitSprite_DepthSort](../functions/UnitSprite_DepthSort.md)
- Written by: [CharaRender_LoadMapLights](../functions/CharaRender_LoadMapLights.md)

## Notes

The records are indexed by the character's drawing slot, so a character that has no slot yet (not found when the event starts) gets none; the loader sets block +324 in that case.

## Open questions

? which way a positive bias moves the sprite in the draw order; ? the reader of block +324.
