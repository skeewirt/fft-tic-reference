# AiTileStorageIsSixteenBySixteen

- **Kind:** observed behaviour
- **Scope:** engine (battle AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [g_AiNearScore](../globals/g_AiNearScore.md), [g_AiTileDistance](../globals/g_AiTileDistance.md), [g_AiTileWorth](../globals/g_AiTileWorth.md), [g_AiWalkableRows](../globals/g_AiWalkableRows.md), [g_AiReachRows](../globals/g_AiReachRows.md), [Ai_PlanStart](../functions/Ai_PlanStart.md), [Ai_FillDistances](../functions/Ai_FillDistances.md), [Ai_WeighReachTiles](../functions/Ai_WeighReachTiles.md), [Ai_ChooseReachTile](../functions/Ai_ChooseReachTile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Besides its row words the battle AI keeps three arrays of a value per tile, 16 columns by 18 rows a level; 25 functions read or write the AI's tiles.

## Behavior

- V: the block from 0x141871814 to 0x14187230C holds them all: the near score, the distance and the worth (x + 16 y + 288 level), then the row words (g_AiReachRows three sets, g_AiOverlayRows, g_AiTargetRows, g_AiWorkRows, g_AiWalkableRows).
- V: found by every instruction's operand, not by cross-references: g_AiNearScore is reached only as g_AiCurrentAction plus an offset and has no reference of its own.
- V: the 25: Ai_BuildReachRows, Ai_PlanStart, sub_140320E18, Ai_PlanApproach, Ai_ChooseReachTile, Ai_ReachWithinDistance, Ai_PlanUnitOrTileTargets, Ai_PlanUnitPairs, Ai_SearchTargetTiles, Ai_TakeLowestTargetTile, Ai_BuildTargetTileMasks, RangeOverlay_BuildRowMasks, Ai_TryTargetTile, sub_14038BC00, sub_14038BF34, sub_14038C47C, AiTiles_TakeRandom, AiTiles_Count, sub_14038CA28, Ai_PlanKeepRange, sub_14038CEC4, sub_14038D65C, Ai_ReachChosenOnly, Ai_FillDistances, Ai_WeighReachTiles.

## Notes

Battle_SaveCapture and Battle_RestoreCapture copy the whole block with a battle in progress.

## Open questions

None recorded.
