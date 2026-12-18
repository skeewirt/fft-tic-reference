# AiTiles_TakeRandom

- **Address:** `0x14038C688`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long AiTiles_TakeRandom(uint16_t *set, uint8_t *tile, int count)`
- **Callers:** sub_14038BF34
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes one tile of a set at random: the count-th draw of the generator decides which.

## Behavior

- V: one draw of the generator (xmmword_1408E5FC8), (draw & 0x7FFF) % count tiles skipped in scan order, the next one written as x, level, y, 0 and taken out of the set. 0 when count is 0 or the set holds fewer.

## Referenced by

- Called by: [sub_14038BF34](sub_14038BF34.md)
- Observed behaviours: [AiStatusesPlanTheirOwnWay](../behaviors/AiStatusesPlanTheirOwnWay.md), [BattleAndAiShareOneGenerator](../behaviors/BattleAndAiShareOneGenerator.md)

## Open questions

None recorded.
