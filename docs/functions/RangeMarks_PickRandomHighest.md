# RangeMarks_PickRandomHighest

- **Address:** `0x1402824A8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int RangeMarks_PickRandomHighest(int chosen_only)`
- **Callers:** BattleRange_PickRandomTile
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks one tile at random among those with the highest mark in g_BattleRangeMarks (byte 0 of each entry) and returns its number, or -1 when no tile is marked.

## Behavior

- V: walks all 512 tiles (range marks by 5 bytes, byte 5 of the tile records by 8, up to the table's end); with chosen_only not 0 only tiles whose byte 5 is negative as a signed byte (its top bit, the flag BattleRange_PickRandomTile sets) count.
- V: starts at the highest mark found; while it is above the lowest, a draw of the game's random number generator (xmmword_1408E5FC8, xorshift) stops there half the time (100 x (r & 0x7FFF) < 0x190000, that is r & 0x7FFF < 16,384), else it steps one mark down; at the lowest mark it stops. Then one of the tiles with that mark is picked by a second draw.
- V: the tile number is the walk's count: x + width x y + 256 x level.

## Referenced by

- Called by: [BattleRange_PickRandomTile](BattleRange_PickRandomTile.md)
- Observed behaviours: [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md)

## Open questions

None recorded.
