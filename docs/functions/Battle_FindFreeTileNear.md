# Battle_FindFreeTileNear

- **Address:** `0x140283784`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Battle_FindFreeTileNear(int slot, int16_t *tile)`
- **Callers:** Battle_TurnStep (2 sites), sub_14020435C, BattleAct_EndStep, BattleAct_NoEffectStep
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds a tile near a unit where it can be put down, and keeps it from being given twice.

## Behavior

- V: marks byte 2 of the range marks (5 bytes a tile, 256 tiles a level): the tile of every other unit with a slot byte that is not 0xFF, and the tiles this function gave before (3 bytes each, x, y and level, at 0x1417FFCC0; their number is the dword 0x1411A7274).
- V: goes outward from the unit's tile by the number of steps, both levels of a tile: first up to 3 steps, only tiles from 10 below to 4 above the unit's (heights in half steps); then up to 16 steps at any height.
- V: a tile must not be marked, must have neither bit 0x01 nor 0x02 in its byte +6, a value of 2 at most in the high three bits of its byte +3 and in the low five, and a surface (the low six bits of byte +0) other than 18 and 28.
- V: the tile found goes to tile[0] = x, tile[1] = level, tile[2] = y and into the list of given tiles; returns 0, or -1 when there is none.
- V: the length of the list of given tiles is not tested.

## State touched

- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md), [g_BattleTileTable](../globals/g_BattleTileTable.md)
- Writes: [g_BattleRangeMarks](../globals/g_BattleRangeMarks.md)

## Notes

Source: exe code read 2026-12-26. Read whole. The unit's tile is read at 0x141853D2F + 512 x slot.

## Open questions

? when the list of given tiles is emptied; ? how many it has room for.
