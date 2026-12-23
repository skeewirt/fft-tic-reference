# ProjectilePath_SolveStraight

- **Address:** `0x140312ED0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int ProjectilePath_SolveStraight(int sourceIndex, const short *tile, int targetIndex)`
- **Callers:** sub_140280170
- **Callees:** SceneObject_GetLookHeightByUnitIndex, Ai_CollectObstacleUnits, SceneUnit_BuildPoint, BattleMap_GetTileRecord, Fixed_Sqrt, Ai_LinePathClear

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Solves the path of a straight shot from a unit to a target unit or tile: stores its start, end, pitch and what it runs into.

## Behavior

- V: the start point (three words from 0x14186D778: x, height, z) is the source unit's point raised by two thirds of its look height (SceneObject_GetLookHeightByUnitIndex); the end point (three words from 0x14186D780) is the target unit's point raised by a part of its look height, or with target -1 the middle of the tile (28 units a tile, + 14; height -12 x the tile record's byte +2). tile is x, layer, y.
- V: word_1437A5C14 gets the shot's pitch (4096 a turn) from atan2 of the height difference over the flat distance; BattleAnim_SelectWeaponMotion picks the bow's high, level or low motion by it.
- V: Ai_CollectObstacleUnits lists the units in the way and Ai_LinePathClear walks the line; a clear line returns the target index, a blocked one dword_1437A5C10 (what it ran into).
- V (seen live 2026-12-23): for a weapon with the straight shot flag aimed over a hillside the preview read 0 % and 'Will Not Hit Target'; a clear line of 3 tiles and 2 read 100 %.

## State touched

- Calls: [SceneObject_GetLookHeightByUnitIndex](SceneObject_GetLookHeightByUnitIndex.md), [Ai_CollectObstacleUnits](Ai_CollectObstacleUnits.md), [SceneUnit_BuildPoint](SceneUnit_BuildPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Fixed_Sqrt](Fixed_Sqrt.md), [Ai_LinePathClear](Ai_LinePathClear.md)

## Notes

Name is ours (was sub_140312ED0). ProjectilePath_Solve is the one for an arc (bows); SceneUnit_MeasureRange stores the same two points without testing for obstacles.

## Open questions

None recorded.
