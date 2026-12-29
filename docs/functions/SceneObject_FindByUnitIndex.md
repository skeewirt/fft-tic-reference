# SceneObject_FindByUnitIndex

- **Address:** `0x140260ABC`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `SceneObject *SceneObject_FindByUnitIndex(int unit_index)`
- **Callers:** BattleFormation_DrawUnits
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Walks the scene object list and returns the object whose battle unit record has the given unit index, or null.

## Behavior

- V: the list head is `qword_140D3A410` (next pointer at +0); the object's battle unit record pointer is at +0x148 and its unit index at record +444.
- V (2026-12-26): the record's field is a byte (+0x1BC), compared with the argument as a 16-bit value; a small function without an entry in the exe's unwind table.
- V (2026-12-26): 63 places in 49 functions call it. Each call walks the list from its head.

## Referenced by

- Called by: [Ai_SolveArcs](Ai_SolveArcs.md), [BattleAct_EndStep](BattleAct_EndStep.md), [BattleFormation_DrawUnits](BattleFormation_DrawUnits.md), [BattleMsg_AnnounceAction](BattleMsg_AnnounceAction.md), [BattleState_ShowGrowth](BattleState_ShowGrowth.md), [BattleTarget_PickTileStep](BattleTarget_PickTileStep.md), [BattleTask_ActorForecastPanel](BattleTask_ActorForecastPanel.md), [BattleUnit_SetStatusVisual](BattleUnit_SetStatusVisual.md), [Battle_MenuIdOfUnit](Battle_MenuIdOfUnit.md), [Battle_TimelineFocusCamera](Battle_TimelineFocusCamera.md), [Deployment_AreaOfPlacedUnit](Deployment_AreaOfPlacedUnit.md), [MoveProgram_Fall](MoveProgram_Fall.md), [MoveProgram_ToTarget](MoveProgram_ToTarget.md), [PreviewUnit_ResolveShape](PreviewUnit_ResolveShape.md), [SceneObject_GetLookHeightByUnitIndex](SceneObject_GetLookHeightByUnitIndex.md), [SceneUnit_BuildStrikeRecord](SceneUnit_BuildStrikeRecord.md), [SceneUnit_FaceToward](SceneUnit_FaceToward.md), [SceneUnit_MountAtMoveEnd](SceneUnit_MountAtMoveEnd.md), [SceneUnit_PlayWeaponSound](SceneUnit_PlayWeaponSound.md), [SceneUnit_StepSequence](SceneUnit_StepSequence.md), [UnitPanel_FillEffectLine](UnitPanel_FillEffectLine.md), [sub_1401EA2F0](sub_1401EA2F0.md)
- Observed behaviours: [DrawnUnitsAreFoundByWalkingOneList](../behaviors/DrawnUnitsAreFoundByWalkingOneList.md), [EmptyUnitRecordsKeepTheirNumber](../behaviors/EmptyUnitRecordsKeepTheirNumber.md), [SceneUnitShapeIsTheQueueWord](../behaviors/SceneUnitShapeIsTheQueueWord.md)

## Open questions

None recorded.
