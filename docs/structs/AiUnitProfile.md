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
| <a id="order_byte_6"></a>`0x6` | order_byte_6 | `uint8` | V | Unit +411 (battle entry +37), then rewritten by the AI: bit 0 = has a line or arc action (flags4 bit 22 / 23; read by Ai_PickMoveTileKeepingRange); bit 1 = has an HP-healing action (flags4 bits 7 + 0; no reader found); bit 2 = mostly helping actions (more than 76/128), cleared by Ai_SurveyTargets for the unit with the lowest share (no reader found); bit 3 set / cleared by Ai_UnitTurnStep, read by Ai_PlanApproach and Ai_PlanKeepRange. |
| <a id="order_byte_7"></a>`0x7` | order_byte_7 | `uint8` | V | Unit +412 (battle entry +38): with order bit 0x08, bit 0x04 makes the AI mode 17. Then the unit's condition bits, set each AI turn: bit 0 HP below half; bit 1 MP below half (or below its highest MP cost, +9); 0x08 (sub_14031F68C); 0x10 unit excluded (Ai_LeavesUnitOut); 0x20 KO without Reraise; 0x40 KO with Reraise; 0x80 HP below 3/4 (Battle_AITurnPrepare). The worth test reads bits 0 and 1 for flags4 bits 7 / 6. |
| <a id="side"></a>`0x8` | side | `uint8` | V | Unit +413 (battle entry +39), then set by Battle_AITurnPrepare: 1 = on the other side from the acting unit. Ai_ActionWorthOnUnit and Ai_SimulateActionOnTargets test it with flags4 bits 0 / 1. |
| <a id="mp_cost_max"></a>`0x9` | mp_cost_max | `uint8` | V | Highest non-zero MP cost (g_AiCurrentAction +18, the third byte of dword_1418716B0) over the unit's counted actions; starts at 0. |
| <a id="mp_cost_min"></a>`0xA` | mp_cost_min | `uint8` | V | Lowest such MP cost; starts at 0xFF. The worth test compares an enemy's MP with it for flags4 bit 6. |
| <a id="share_mp_cost"></a>`0xB` | share_mp_cost | `uint8` | V | 4 x (counted actions with an MP cost) / all actions. |
| <a id="share_voiced"></a>`0xC` | share_voiced | `uint8` | V | 4 x (counted actions with flags4 bit 8, voiced: g_AiCurrentAction +14 & 0x01) / all actions; the AI value of Silence on this unit scales with it (0x14038A8A5). |
| <a id="share_hampered_by_blindness"></a>`0xD` | share_hampered_by_blindness | `uint8` | V | 4 x (counted actions with flags4 bit 9: +14 & 0x02) / all actions; the AI value of Blindness on this unit scales with it (0x14038A8AB); Battle_AITurnRun reads this byte. |
| <a id="reach_hurting"></a>`0xE` | reach_hurting | `uint8` | V | On the acting unit's record (through qword_1418724D8): the shortest reach (range + area) of its hurting actions (Ai_SurveyTargets). |
| <a id="reach_helping"></a>`0xF` | reach_helping | `uint8` | V | The same for its helping actions (flags4 bit 0); halved for command kind 1. |

## Behavior

- V: an action counts when its g_AiCommandTable flag byte lacks bit 0x08; 'all actions' is every action of the unit's row (up to 34).

## Notes

Detail and evidence: the function sheet Ai_BuildUnitProfile.

## Open questions

? what the tile (+0..+2) drives in the AI turn; ? readers of +6 bits 1 and 2 (none found).
