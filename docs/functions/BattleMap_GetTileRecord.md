# BattleMap_GetTileRecord

- **Address:** `0x140249000`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char *__fastcall BattleMap_GetTileRecord(int x, int y, int layer)`
- **Callers:** More than 100 call sites, among them EffectAnchor_GetPoint, EffectEmitter_Spawn, EventScript_Run, SceneUnit_MeasureRange and UnitSprite_DepthSort
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the address of the 8-byte tile record for a map position, clamping every coordinate into the map. It never returns null.

## Behavior

- V: x is clamped to 0..width-1 using the width byte of `g_BattleMapSize`, y to 0..H-1 using the byte at 0x140C6AD6B (the height byte of the same pair), and the layer to 0..1.
- V: the record address is `g_BattleTileTable` + 8*x + 8*width*y + 2048*layer.
- V: a special first step lowers y to H-1 when the battle state is 52, `dword_140782A94` is 275 and the loaded map id is 8; the clamp that follows already gives the same result, so the step changes nothing.
- V: callers that compare the result with null (for example `ClutFade_UnitSlotByTerrain`) test for a case this function cannot produce.
- V: none of the ten readers of the terrain ability table calls this accessor: each inlines the same fetch (2048 x layer + 8 x x + 8 x width x y into g_BattleTileTable, taking x, y and the layer from the unit record's tile bytes at +0x4F, +0x50 and bit 7 of +0x51, read in those readers), so the tile fetch has three spellings: the unit record, an explicit {x, layer, y} triple and unit slot 0 through absolute addresses.

## Referenced by

- Called by: [Ai_SolveArcs](Ai_SolveArcs.md), [BattleCamera_SetPointAndAngles](BattleCamera_SetPointAndAngles.md), [BattleCamera_SnapForCursorTile](BattleCamera_SnapForCursorTile.md), [BattleCamera_TurnForTile](BattleCamera_TurnForTile.md), [BattleTarget_PickTileStep](BattleTarget_PickTileStep.md), [ClutFade_UnitSlotByTerrain](ClutFade_UnitSlotByTerrain.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [EffectCamera_SetFocusTarget](EffectCamera_SetFocusTarget.md), [EffectCamera_TurnForTile](EffectCamera_TurnForTile.md), [EffectCb_ParticleEmitterSpawner](EffectCb_ParticleEmitterSpawner.md), [EffectCb_ProfiledTubeMesh](EffectCb_ProfiledTubeMesh.md), [EffectCb_RibbonBurst4x16](EffectCb_RibbonBurst4x16.md), [EffectCb_RibbonBurst8x8](EffectCb_RibbonBurst8x8.md), [EffectCb_RibbonBurstWithHeads](EffectCb_RibbonBurstWithHeads.md), [EffectCb_RoundMesh16x8](EffectCb_RoundMesh16x8.md), [EffectCb_SweptSurfaceMesh](EffectCb_SweptSurfaceMesh.md), [EffectCb_SweptSurfaceMeshHalf](EffectCb_SweptSurfaceMeshHalf.md), [EffectCb_TubeMesh8x8](EffectCb_TubeMesh8x8.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectSequence_SpawnGroup7AtTile](EffectSequence_SpawnGroup7AtTile.md), [MapFace_DepthStep](MapFace_DepthStep.md), [ProjectilePath_HitTest](ProjectilePath_HitTest.md), [ProjectilePath_Solve](ProjectilePath_Solve.md), [ProjectilePath_SolveStraight](ProjectilePath_SolveStraight.md), [SceneUnit_BuildShadowQuad](SceneUnit_BuildShadowQuad.md), [SceneUnit_CycleStatusIcon](SceneUnit_CycleStatusIcon.md), [SceneUnit_FrameRecord](SceneUnit_FrameRecord.md), [SceneUnit_MeasureRange](SceneUnit_MeasureRange.md), [UnitSprite_DepthSort](UnitSprite_DepthSort.md), [sub_140262808](sub_140262808.md), [sub_14027032C](sub_14027032C.md), [sub_14034DE90](sub_14034DE90.md)
- Observed behaviours: [BattleMapHoldsTwoLevelsOf256Tiles](../behaviors/BattleMapHoldsTwoLevelsOf256Tiles.md)

## Notes

Whole body read (133 bytes).

## Open questions

None.
