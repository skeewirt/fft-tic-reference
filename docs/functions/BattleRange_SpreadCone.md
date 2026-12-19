# BattleRange_SpreadCone

- **Address:** `0x14027F684`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleRange_SpreadCone(int direction, int x, int y, uint8 depth)`
- **Callers:** BattleRange_MarkConeAbility
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Marks a triangle that opens away from a tile: on step k ahead, k tiles to each side.

## Behavior

- V: direction 0 = +x, 2 = -x, 4 = -y, 6 = +y (another value spreads nothing along an axis).
- V: for each step k from 1 to depth - 1 it marks, on the row k + 1 tiles ahead of (x, y), the k tiles on each side of that row's middle tile (range mark byte 0 a value of at most depth on both levels, byte 1 = 1); tiles off the map are left out, and a row whose middle tile is off the map is skipped.
- V: it never marks the middle tiles themselves: BattleRange_MarkConeAbility marks the line ahead first.
- I: with the line, the area is 1 tile wide right after the unit, then 3, then 5, up to depth tiles ahead: the cone of ability 220.

## Referenced by

- Called by: [BattleRange_MarkConeAbility](BattleRange_MarkConeAbility.md)

## Open questions

None recorded.
