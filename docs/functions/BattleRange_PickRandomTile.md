# BattleRange_PickRandomTile

- **Address:** `0x1402826B0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `BYTE *BattleRange_PickRandomTile(void)`
- **Callers:** BattleAction_GetRangeInfo
- **Callees:** RangeMarks_PickRandomHighest

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

For an ability that lands on a random tile of its area, chooses that tile and makes it the only one with bit 0x80 of byte 5.

## Behavior

- V: BattleAction_GetRangeInfo calls it after BattleRange_ApplyShape when the ability record's byte 4 has bit 0x08 and no forecast is being worked out (g_BattleSimulating 0).
- V: asks RangeMarks_PickRandomHighest for a tile among those already flagged (1), else among all (0; byte 2 of xmmword_1407B0760 = 1 then), else tile 0.
- V: clears bit 0x80 of byte 5 on all 512 tiles, sets it on the chosen one, and stores its level (tile / 256), y and x into bytes 14, 13 and 12 of xmmword_1407B0760; byte 1 of every range mark is cleared.
- V: y and x are taken from the low byte of the tile number ((u8)tile / width, (u8)tile % width): right only while a level has 256 tiles.

## State touched

- Calls: [RangeMarks_PickRandomHighest](RangeMarks_PickRandomHighest.md)

## Referenced by

- Called by: [BattleAction_GetRangeInfo](BattleAction_GetRangeInfo.md)
- Observed behaviours: [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md)

## Open questions

None recorded.
