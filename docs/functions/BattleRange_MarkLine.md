# BattleRange_MarkLine

- **Address:** `0x140281198`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleRange_MarkLine(int direction, int x, int y)`
- **Callers:** BattleRange_MarkLinePasses, BattleRange_MarkConeAbility
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Walks from a tile in one of the four map directions and flags every tile on the way that the area already marks.

## Behavior

- V: direction 0 = +x, 2 = -x, 4 = -y, 6 = +y; any other value does nothing.
- V: up to 32 steps, starting on the given tile itself, stopping at the map's edge (width g_BattleMapSize, depth the byte after it).
- V: on each tile whose range mark byte 0 is not 0 it sets byte 1 to 1, on both levels (the level-1 marks 256 tiles on); a tile with no mark is passed over, so the walk goes on through gaps.
- I: byte 1 is a keep flag: the callers clear byte 0 of every tile whose byte 1 is 0 afterwards.

## Referenced by

- Called by: [BattleRange_MarkConeAbility](BattleRange_MarkConeAbility.md), [BattleRange_MarkLinePasses](BattleRange_MarkLinePasses.md)

## Open questions

None recorded.
