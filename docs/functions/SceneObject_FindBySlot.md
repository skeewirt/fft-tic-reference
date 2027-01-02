# SceneObject_FindBySlot

- **Address:** `0x140260A98`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void *SceneObject_FindBySlot(int16_t slot)`
- **Callers:** About 121 routines with 207 call sites, including EventScript_Run (more than ten sites), EventRef_ResolveSlot (the ref 105 path), EventMessage_Task (2) and many scene and world-map routines.
- **Callees:** None (pure list walk)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the object list node for a slot number. It returns the node or null, and it is the most widely called lookup in the scene code.

## Behavior

- V: walks a singly linked list from the head in `qword_140D3A410`. The next pointer is the qword at node +0, and the list ends at null.
- V: a node's key is the low byte of the qword at node +8. The test compares that byte with the argument as a 16-bit value, so only slots 0 to 255 can match; negative values and values above 255 never match.
- V: returns the first matching node pointer, or null when the list ends. It reads no other field and writes nothing.
- I: a node is one object record of the scene object list, and the slot is the object's id byte.

## Referenced by

- Called by: [BattleAct_EndStep](BattleAct_EndStep.md), [BattleAct_SetupEffect](BattleAct_SetupEffect.md), [BattleAction_AwardAndClear](BattleAction_AwardAndClear.md), [BattleEventCond_Eval](BattleEventCond_Eval.md), [BattleMove_TakeBack](BattleMove_TakeBack.md), [Battle_CommandTask](Battle_CommandTask.md), [Battle_TurnStep](Battle_TurnStep.md), [ClutFade_UnitSlotByTerrain](ClutFade_UnitSlotByTerrain.md), [DeepDungeon_FinishLightChange](DeepDungeon_FinishLightChange.md), [Deployment_PlaceUnitAtCursor](Deployment_PlaceUnitAtCursor.md), [Deployment_RejoinEditedUnit](Deployment_RejoinEditedUnit.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [EffectCamera_SetFocusTarget](EffectCamera_SetFocusTarget.md), [EffectCb_SpiralAtUnit](EffectCb_SpiralAtUnit.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md), [EffectScript_StartTargetPhase](EffectScript_StartTargetPhase.md), [EffectScript_StartTimelinePhase](EffectScript_StartTimelinePhase.md), [EffectSequence_ItemFlight](EffectSequence_ItemFlight.md), [EffectSequence_ProjectileFlight](EffectSequence_ProjectileFlight.md), [EffectSequence_SpawnGroup7AtTile](EffectSequence_SpawnGroup7AtTile.md), [Effect_RunStateMachine](Effect_RunStateMachine.md), [EventBalloon_MeasureWidth](EventBalloon_MeasureWidth.md), [EventBlock_ApplyOperands](EventBlock_ApplyOperands.md), [EventObject_MoveWorker](EventObject_MoveWorker.md), [EventRef_ResolveSlot](EventRef_ResolveSlot.md), [EventRef_ResolveSlotForMessage](EventRef_ResolveSlotForMessage.md), [EventSprite_ApplyPalette](EventSprite_ApplyPalette.md), [EventSprite_BindUnit](EventSprite_BindUnit.md), [EventSubScript_RunTask](EventSubScript_RunTask.md), [EventUnitMove_Task](EventUnitMove_Task.md), [EventUnitRows_Reset](EventUnitRows_Reset.md), [EventUnitStatus_RefreshNode](EventUnitStatus_RefreshNode.md), [EventUnit_WaitIdle](EventUnit_WaitIdle.md), [LookQueue_AddFreeSprite](LookQueue_AddFreeSprite.md), [SceneGroup_SetFlag04](SceneGroup_SetFlag04.md), [SceneObject_GetDirection16](SceneObject_GetDirection16.md), [SceneObject_GetLookHeightBySlot](SceneObject_GetLookHeightBySlot.md), [ScenePreview_ClaimForUnit](ScenePreview_ClaimForUnit.md), [ScenePreview_IndexOfSlot](ScenePreview_IndexOfSlot.md), [SceneUnit_AddPosition](SceneUnit_AddPosition.md), [SceneUnit_ApplyFlagRow](SceneUnit_ApplyFlagRow.md), [SceneUnit_ApplyModeAndAction](SceneUnit_ApplyModeAndAction.md), [SceneUnit_CallbackSend19](SceneUnit_CallbackSend19.md), [SceneUnit_CopyField4C](SceneUnit_CopyField4C.md), [SceneUnit_Draw](SceneUnit_Draw.md), [SceneUnit_FaceToward](SceneUnit_FaceToward.md), [SceneUnit_GetFacingQuarter](SceneUnit_GetFacingQuarter.md), [SceneUnit_LandWeaponStrike](SceneUnit_LandWeaponStrike.md), [SceneUnit_LetRiderGo](SceneUnit_LetRiderGo.md), [SceneUnit_MountAtMoveEnd](SceneUnit_MountAtMoveEnd.md), [SceneUnit_ReleasePartner](SceneUnit_ReleasePartner.md), [SceneUnit_RequestMotion](SceneUnit_RequestMotion.md), [SceneUnit_ResetAndQueue4](SceneUnit_ResetAndQueue4.md), [SceneUnit_ResetFields](SceneUnit_ResetFields.md), [SceneUnit_SeatRider](SceneUnit_SeatRider.md), [SceneUnit_SetFlag156](SceneUnit_SetFlag156.md), [SceneUnit_StepSequence](SceneUnit_StepSequence.md), [SceneUnit_SyncControlFlag](SceneUnit_SyncControlFlag.md), [SceneUnit_TestGroupMember](SceneUnit_TestGroupMember.md), [SceneUnit_UpdateMotion](SceneUnit_UpdateMotion.md), [SceneUnit_UpdateNearFlag](SceneUnit_UpdateNearFlag.md), [SceneUnit_ZeroPosAndReset](SceneUnit_ZeroPosAndReset.md), [sub_14020435C](sub_14020435C.md), [sub_14020B90C](sub_14020B90C.md), [sub_14020BFD4](sub_14020BFD4.md), [sub_140233588](sub_140233588.md)
- Observed behaviours: [DrawnUnitsAreFoundByWalkingOneList](../behaviors/DrawnUnitsAreFoundByWalkingOneList.md)

## Notes

The slot passed here is the same slot number that EventRef_ResolveSlot returns. Only node +0, +8 and +328 are read by the functions in this group.

## Open questions

The rest of the node layout, what creates and removes nodes, and why the key is compared as one byte.
