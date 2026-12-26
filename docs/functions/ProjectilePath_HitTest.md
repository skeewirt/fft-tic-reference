# ProjectilePath_HitTest

- **Address:** `0x1403125D0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char ProjectilePath_HitTest(int *units, int *point)`
- **Callers:** Ai_ArcPathClear, Ai_LinePathClear
- **Callees:** BattleMap_GetTileRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a point of a projectile's path lies inside a tile of the map or inside a unit.

## Behavior

- V: the tile is the point divided by 28. A tile is solid from its top down through its thickness (byte 5 low 5 bits, in steps of 12), and down to height 0 when the thickness is 0; the lower level is tested first, then the upper one.
- V: the tile's top is its height (byte 2) alone: the slope (byte 3 low 5 bits) is not read, so a sloping tile counts as flat at its low end and a path may pass through the part of a slope above it (sub_140262808 counts it).
- V: a hit on a tile stores the level in word_1437A5C1A and bits 4..6 of the tile's byte 6 in dword_1437A5C24.
- V: a unit is hit within 8 of its middle in x and z and within its height.
- V (2026-12-26): the unit that was hit goes to 0x1437A5C10.

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Referenced by

- Called by: [Ai_ArcPathClear](Ai_ArcPathClear.md), [Ai_LinePathClear](Ai_LinePathClear.md)
- Observed behaviours: [PerUnitArraysInsideBattleObjectsAreTwentyOneWide](../behaviors/PerUnitArraysInsideBattleObjectsAreTwentyOneWide.md), [ShotObstacles](../behaviors/ShotObstacles.md)

## Notes

dword_1437A5C24 is read only by ProjectilePath_Solve, which keeps it for the arc it returns; nothing reads it after that.

## Open questions

None recorded.
