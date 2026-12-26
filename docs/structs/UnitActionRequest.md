# UnitActionRequest

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What a unit is about to do: who, which command and ability, and the unit or tile it is aimed at. It lies in the unit record at +0x1A0; the drawing object and the current action keep copies.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="actor"></a>`0x0` | actor | `uint8` | V | The acting unit's battle slot. |
| <a id="command"></a>`0x1` | command | `uint8` | V | The command's number (18 is Jump). |
| <a id="ability"></a>`0x2` | ability | `uint16` | V | The ability word. |
| <a id="target_kind"></a>`0xA` | target_kind | `uint8` | V | 5 a tile, 6 a unit. |
| <a id="target_unit"></a>`0xB` | target_unit | `uint8` | V | The battle slot aimed at, with kind 6. |
| <a id="tile_x"></a>`0xC` | tile_x | `uint16` | V | The tile's x. |
| <a id="tile_layer"></a>`0xE` | tile_layer | `uint16` | V | The tile's level. |
| <a id="tile_y"></a>`0x10` | tile_y | `uint16` | V | The tile's y. |
| <a id="unused_12"></a>`0x12` | unused_12 | `uint8[2]` | V | Copied with the record; no instruction reads or writes these two bytes by themselves. |

## Behavior

- V: it is always copied whole: from the unit record (+0x1A0) to the drawing object (+0x178) and to the current action.

## Open questions

? the words +4, +6 and +8 in every case (the item of an item command lies there).
