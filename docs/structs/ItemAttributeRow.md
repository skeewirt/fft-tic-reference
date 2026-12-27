# ItemAttributeRow

- **Kind:** structure
- **Area:** [Items and shops](../areas/items.md)
- **Size:** 26 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Equipment attribute record.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="stat_bonus"></a>`0x0` | stat_bonus | `uint8[3]` | V | Added to unit work +59..+61 (capped 255) and summed with +56..+58 (I: PA, MA and Speed bonuses). |
| <a id="move_bonus"></a>`0x3` | move_bonus | `uint8` | V | Added to unit work +66 (Move, capped 0xFD). |
| <a id="jump_bonus"></a>`0x4` | jump_bonus | `uint8` | V | Added to unit work +67 (Jump, capped 7). |
| <a id="status_a"></a>`0x5` | status_a | `uint8[5]` | V | ORed into unit work +0x57 (innate_status_a): statuses the wearer always has. |
| <a id="status_b"></a>`0xA` | status_b | `uint8[5]` | V | ORed into unit work +0x5C (innate_status_b): statuses the wearer is immune to. |
| <a id="status_c"></a>`0xF` | status_c | `uint8[5]` | V | ORed into unit work +0x61 (status_effective): statuses at battle start. |
| <a id="elements"></a>`0x14` | elements | `uint8[5]` | V | ORed into unit work +0x76..+0x7A: absorb, null, half and weak element masks (Formula_ElementAffinity) and a fifth mask (I: strengthen; the Flame Rod sets fire there, the Black Robe fire, lightning and ice, Excalibur holy). |
| <a id="flag25"></a>`0x19` | flag25 | `uint8` | V | JP Boost from the equipment: non-zero sets bit 0x800 of unit work +504, and Battle_AwardUnitJp multiplies the acting unit's JP by 1.5 when that bit is set (the support ability JP Boost sets unit +153 bit 0x40 instead, x 3 / 2 in integers). In stock only attribute row 80 sets it. |

## Referenced by

- Described by tables: [ItemAttributes](../tables/ItemAttributes.md)

## Open questions

None recorded.
