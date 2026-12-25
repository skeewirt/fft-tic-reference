# Ai_TryTargetTile

- **Address:** `0x140389D84`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_TryTargetTile(int x, int y, int layer)`
- **Callers:** Ai_SearchTargetTiles, Ai_PlanUnitOrTileTargets, Ai_PlanUnitPairs
- **Callees:** Ai_CollectObstacleUnits, Ai_LinePathClear, Ai_SolveArcs, Ai_ArcPathClear, BattleRange_MarkRing, SceneUnit_BuildPoint, Unit_GetActionGateState, Fixed_Sqrt, sub_14038A410

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tests whether the current AI action can be aimed at a tile, including the path rules of line and arc actions.

## Behavior

- V: for flags4 bit 22 (straight path), bit 23 (arc path) or target mode 6, the tile must hold a unit: the loop over the 21 battle units compares x +0x4F, y +0x50 and the layer bit (+0x51 >> 7).
- V: bit 22: the obstacle list is built (Ai_CollectObstacleUnits) and the straight segment from the user is checked (Ai_LinePathClear); skipped for command kind 1 (Item) at a Manhattan distance of 1 or less (0x14038A1CA).
- V: bit 23: the two arc solutions (Ai_SolveArcs) are computed and each is walked (Ai_ArcPathClear); the tile is accepted when either arc is clear (0x14038A081).
- V: it also reads +15 sign and +15 & 0x40; the battle units are read at 0x141853CE0 + slot x 0x200 as the image base (in a register) plus a displacement (0x14038A024..0x14038A070), and g_AiTargetUnit takes the slot found, or 21 for none (0x14038A072, 0x14038A078); SceneUnit_BuildPoint and atan2f turn tile positions into points and angles.

## State touched

- Calls: [Ai_CollectObstacleUnits](Ai_CollectObstacleUnits.md), [Ai_LinePathClear](Ai_LinePathClear.md), [Ai_SolveArcs](Ai_SolveArcs.md), [Ai_ArcPathClear](Ai_ArcPathClear.md), [BattleRange_MarkRing](BattleRange_MarkRing.md), [SceneUnit_BuildPoint](SceneUnit_BuildPoint.md), [Unit_GetActionGateState](Unit_GetActionGateState.md), [Fixed_Sqrt](Fixed_Sqrt.md)
- Reads: [g_AiCurrentAction](../globals/g_AiCurrentAction.md)

## Referenced by

- Called by: [Ai_PlanUnitOrTileTargets](Ai_PlanUnitOrTileTargets.md), [Ai_PlanUnitPairs](Ai_PlanUnitPairs.md), [Ai_SearchTargetTiles](Ai_SearchTargetTiles.md)
- Observed behaviours: [AiSeesSixteenColumnsAndEighteenRows](../behaviors/AiSeesSixteenColumnsAndEighteenRows.md)

## Notes

Name is ours.

## Open questions

None recorded.
