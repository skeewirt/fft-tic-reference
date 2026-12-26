# BattleAct_EndStep

- **Address:** `0x1402059AC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64 BattleAct_EndStep(void)`
- **Callers:** sub_14020CC50
- **Callees:** BattleAct_GetActorObject, sub_1400DF354, SceneObject_FindByUnitIndex, BattleMsg_QueueTargetResults, Battle_ApplyCasterResult, sub_140283784, sub_140268F68, SceneObject_FindBySlot, ResultLabel_QueueFromUnit, SceneUnit_ApplyStatusVisuals, Jingle_Play, BattleMsg_Dispatch, Guide_TryAutoShow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Battle state 46, the end of an action: reports it to the achievement system, finishes each target, applies the caster's own result and shows its labels.

## Behavior

- V: sets g_BattleState = 46 and gets the acting scene object (BattleAct_GetActorObject); for a player-controlled actor (unit +494 bit 0x08) it sends a BattleActionEndNotification (the actor's record index and the target list) to the achievement manager.
- V: clears g_BattleMsgQueueCount and calls BattleMsg_QueueTargetResults on the scene object of each target in the object's list (count +0x1A9, slots +0x1AA).
- V: Battle_ApplyCasterResult(actor slot) stores its value at object +412; on -1 it calls sub_140283784 and sub_140268F68 (as BattleAct_NoEffectStep does for a target).
- V: then ResultLabel_QueueFromUnit and SceneUnit_ApplyStatusVisuals on the actor's own scene object: the caster's result labels and status visuals come after the targets'.
- V: object byte +446 equal to 6 or 9 plays a jingle and a battle message (6200 or 6201, 6184) and may show a guide page (217, 216).
- V: another branch reads the battle-text byte of the ability animation row (0x140672DA2 + 3 x object dword +0x18C): 6 plays jingle 10, and 43 and other values go to BattleMsg_Dispatch with 0x1800 | the byte (not followed further).
- V: it reads g_SkipRequestSource (the event fast-forward source) into the notification it sends.
- V (2026-12-26): the target list on its stack has 16 places and is filled by the result record's count alone.

## State touched

- Calls: [BattleAct_GetActorObject](BattleAct_GetActorObject.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [BattleMsg_QueueTargetResults](BattleMsg_QueueTargetResults.md), [Battle_ApplyCasterResult](Battle_ApplyCasterResult.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [ResultLabel_QueueFromUnit](ResultLabel_QueueFromUnit.md), [SceneUnit_ApplyStatusVisuals](SceneUnit_ApplyStatusVisuals.md), [Jingle_Play](Jingle_Play.md), [BattleMsg_Dispatch](BattleMsg_Dispatch.md), [Guide_TryAutoShow](Guide_TryAutoShow.md)
- Reads: [g_SkipRequestSource](../globals/g_SkipRequestSource.md), [g_AbilityAnim](../globals/g_AbilityAnim.md)

## Referenced by

- Called by: [sub_14020CC50](sub_14020CC50.md)
- Observed behaviours: [AbilityAnimBytesAndTheirReaders](../behaviors/AbilityAnimBytesAndTheirReaders.md), [AnActionsStrikes](../behaviors/AnActionsStrikes.md), [CodeThatGoesOverAnActionsTargetsWorksWithSixteen](../behaviors/CodeThatGoesOverAnActionsTargetsWorksWithSixteen.md), [WeaponAttackStrikes](../behaviors/WeaponAttackStrikes.md)
- Reads tables: [AbilityAnim](../tables/AbilityAnim.md)

## Notes

Name is ours (IDB: sub_1402059AC; the earlier hand-written sheet sub_1402059AC called it the end-of-action notification task).

## Open questions

? the meaning of object byte +446 values 6 and 9.
