# TheMoveRangeListsSixteenOtherUnits

- **Kind:** observed behaviour
- **Scope:** engine (battle movement)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_MoveRangeSetup](../functions/Battle_MoveRangeSetup.md), [Battle_MoveRange_InitTiles](../functions/Battle_MoveRange_InitTiles.md), [Battle_MoveRange_Commit](../functions/Battle_MoveRange_Commit.md), [Unit_SetTile](../functions/Unit_SetTile.md), [g_MoveBlockers](../globals/g_MoveBlockers.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The list of standing units that movement and paths work from has 16 places. With 18 or more standing units on the map, those in the highest records are not in it.

## Behavior

- V: Battle_MoveRangeSetup walks the records in order and writes one 7-byte entry per standing unit other than the mover into g_MoveBlockers; the walk ends when the write pointer reaches 0x1418826F2, that is after 16 entries (0x14027B116).
- V: the tile flags that movement reads are stamped from these entries, and Battle_MoveRange_Commit decides whether a tile is taken from those flags alone (0x14027B99C).
- I: a standing unit that did not fit can be walked through and its tile can be offered as the end of a move (not seen in play).
- V: Unit_SetTile then only looks for a unit already on the tile (Battle_IsTileOccupied) and, unless the tile's flags forbid it, links the two as rider and mount (BattleUnitMountLinkByte).

## Open questions

None recorded.
