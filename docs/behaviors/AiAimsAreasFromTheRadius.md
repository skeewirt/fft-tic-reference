# AiAimsAreasFromTheRadius

- **Kind:** observed behaviour
- **Scope:** engine (battle AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Action_BuildCurrentAction](../functions/Action_BuildCurrentAction.md), [RangeOverlay_BuildRowMasks](../functions/RangeOverlay_BuildRowMasks.md), [Ai_BuildTargetTileMasks](../functions/Ai_BuildTargetTileMasks.md), [Ai_PlanUnitOrTileTargets](../functions/Ai_PlanUnitOrTileTargets.md), [Ai_SimulateActionOnTargets](../functions/Ai_SimulateActionOnTargets.md), [BattleRange_MarkArea](../functions/BattleRange_MarkArea.md), [g_AiCurrentAction](../globals/g_AiCurrentAction.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle AI picks the tiles to aim an area ability at from diamonds of the ability's range and area radius (record bytes 0 and 1) around the units it may hit, then plays each pick out through the ordinary resolve, which builds the real area.

## Behavior

- V: Action_BuildCurrentAction copies the ability's record bytes 0 and 1 into g_AiCurrentAction +4 (range) and +5 (area radius); for a record whose byte 3 has 0x20 the range is the unit's weapon reach instead.
- V: RangeOverlay_BuildRowMasks builds a diamond of +4, +5 or their sum around a tile; Ai_BuildTargetTileMasks and Ai_PlanUnitOrTileTargets OR such diamonds around the units the action may affect into the set of tiles to try.
- V: each tile tried is played out by Ai_SimulateActionOnTargets through BattleAct_BuildResult, so the units scored are those inside the area BattleRange_MarkArea builds.
- I: an area that reaches further than byte 1 says is aimed only from tiles within byte 1 of a unit: the AI misses aim tiles from which only the far part of the area reaches a unit.
- V (seen live 2026-12-19): while the AI weighed an action, a target's HP read the trial's result (57, then 23, then 57 again) before the turn went on.

## Open questions

None recorded.
