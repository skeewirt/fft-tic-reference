# SceneUnit_RunRebuild

- **Address:** `0x14026A048`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_RunRebuild(void *sceneUnit)`
- **Callers:** SceneUnit_ApplyStatusVisuals
- **Callees:** SceneUnit_ResetAndQueue4, LookPool_ClaimForSprite, SpriteFrames_TableForSprite, SpriteSeq_TableForSprite, BattleAnim_StartMotion, Battle_RebuildUnitInPlace, Ai_BuildUnitProfile, Guide_TryAutoShow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Carries out a waiting change of a unit on the field: the malboro transformation, or a queued reset motion.

## Behavior

- V: reads the scene object's dword +352. Bit 0x80: cleared, and SceneUnit_ResetAndQueue4(object, 4, 31, 0, 0) runs.
- V: bit 0x100 (and not 0x80): cleared; the object takes sprite 146 (LookPool_ClaimForSprite, SpriteFrames_TableForSprite, SpriteSeq_TableForSprite), starts motion 3, and the unit becomes a Malboro (Battle_RebuildUnitInPlace); Ai_BuildUnitProfile builds the AI's view of it again and the three status picture words (+348, +356, +364) are cleared.
- V: for a unit of the player's side it ends with the guide page 226 (Guide_TryAutoShow).
- V (seen live 2026-12-22): it claims a look pool record for sprite 146 but loads no picture into it; in a battle with no malboro the changed unit was drawn as a black shape and its portrait stayed empty (job 130 and shape 146 in its record). With a malboro in the battle its record is already claimed and loaded, and LookPool_ClaimForSprite finds that one (code).

## State touched

- Calls: [SceneUnit_ResetAndQueue4](SceneUnit_ResetAndQueue4.md), [LookPool_ClaimForSprite](LookPool_ClaimForSprite.md), [SpriteFrames_TableForSprite](SpriteFrames_TableForSprite.md), [SpriteSeq_TableForSprite](SpriteSeq_TableForSprite.md), [BattleAnim_StartMotion](BattleAnim_StartMotion.md), [Battle_RebuildUnitInPlace](Battle_RebuildUnitInPlace.md), [Ai_BuildUnitProfile](Ai_BuildUnitProfile.md), [Guide_TryAutoShow](Guide_TryAutoShow.md)

## Referenced by

- Observed behaviours: [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md), [TheBattleSnapshotIsWrittenByTheCaptureAndTheLoad](../behaviors/TheBattleSnapshotIsWrittenByTheCaptureAndTheLoad.md)

## Notes

The name is ours (IDB: sub_14026A048).

## Open questions

None recorded.
