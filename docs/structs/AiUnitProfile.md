# AiUnitProfile

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One unit's AI profile in g_AiUnitProfiles (21 records, one per battle unit index), built by Ai_BuildUnitProfile: the standing order from the unit's battle entry and three counts over its candidate actions.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="order_tile_x"></a>`0x0` | order_tile_x | `uint8` | V | Unit +407 (battle entry +33). I: a tile x. |
| <a id="order_tile_layer"></a>`0x1` | order_tile_layer | `uint8` | V | Bit 7 of unit +409 (battle entry +35). I: the tile's height layer. |
| <a id="order_tile_y"></a>`0x2` | order_tile_y | `uint8` | V | Unit +408 (battle entry +34). I: a tile y. |
| <a id="zero"></a>`0x3` | zero | `uint8` | V | Set to 0. |
| <a id="order_flags"></a>`0x4` | order_flags | `uint8` | V | Unit +409 (battle entry +35): bit 0x08 an order is set; 0x40 the target is named by unit id (+5); 0x10 the unit is sent at that target (unit +493, AI mode 12 or 14); 0x01 / 0x02 / 0x04 gate the AI action kinds 2, 8 and 13 (sub_14038D1EC). |
| <a id="order_target"></a>`0x5` | order_target | `uint8` | V | Unit +410 (battle entry +36): a unit id (unit +401), replaced by that unit's index when it is found. |
| <a id="order_byte_6"></a>`0x6` | order_byte_6 | `uint8` | V | Unit +411 (battle entry +37); Ai_SurveyTargets reads it and clears bit 0x04 in one record. Meaning not decoded. |
| <a id="order_byte_7"></a>`0x7` | order_byte_7 | `uint8` | V | Unit +412 (battle entry +38): with order bit 0x08, bit 0x04 makes the AI mode 17; read by Battle_AITurnPrepare, Ai_ActionWorthOnUnit and other AI functions (not decoded). |
| <a id="order_byte_8"></a>`0x8` | order_byte_8 | `uint8` | V | Unit +413 (battle entry +39); read by Ai_ActionWorthOnUnit and other AI functions (not decoded). |
| <a id="action_byte_max"></a>`0x9` | action_byte_max | `uint8` | V | Highest non-zero value of a byte of the built action (third byte of dword_1418716B0) over the unit's counted actions; starts at 0. |
| <a id="action_byte_min"></a>`0xA` | action_byte_min | `uint8` | V | Lowest such value; starts at 0xFF. |
| <a id="share_action_byte"></a>`0xB` | share_action_byte | `uint8` | V | 4 x (counted actions with that byte non-zero) / all actions. |
| <a id="share_bit_0"></a>`0xC` | share_bit_0 | `uint8` | V | 4 x (counted actions with bit 0x01 of the built action's flags) / all actions. |
| <a id="share_bit_1"></a>`0xD` | share_bit_1 | `uint8` | V | 4 x (counted actions with bit 0x02) / all actions; Battle_AITurnRun reads this byte. |

## Behavior

- V: an action counts when its g_AiCommandTable flag byte lacks bit 0x08; 'all actions' is every action of the unit's row (up to 34).

## Notes

Detail and evidence: the function sheet Ai_BuildUnitProfile.

## Open questions

? what the tile (+0..+2) and the bytes +6..+8 drive in the AI turn; ? the meaning of the action byte behind +9..+11.
