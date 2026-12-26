# Deployment_Finish

- **Address:** `0x1401F014C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Deployment_Finish(void *manager)`
- **Callers:** sub_140210AF0
- **Callees:** SortieConfirm_GetRow, EventVar_Read, sub_140241EC4, sub_140272874, sub_1402F7A90, ClutFade_UnitSlot, Music_StartSceneTracks, EventSlots_ResetAll, SceneTask_WaitFrame

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Ends the deployment state (battle state 84): restores what the deployment setup kept, fades the dimmed units back and restarts the scene music.

## Behavior

- V: when there is no SortieConfirm row for event variable 50 kind 3, restores what Deployment_Start saved in its 21 entries of 24 bytes at manager +2440: scene object word +14 and word +504 (the scene object's own fields, not the unit flag word) and the battle unit's slot byte +1 (scene object +328 -> unit); re-queues the looks (sub_140272874).
- V: for each id listed in dword_1437A02D0 (count dword_1437A019C) calls EventFade_ApplyToUnitGroup with mode 4 and change 0 (at 0x1401F05E6); resets the fades (sub_1402F7A90, ClutFade_UnitSlot(4, 0, 16, ...)); restarts the scene music (Music_StartSceneTracks).
- V: runs on every frame of battle state 84, not once: the manager's word +1960 is the step (0, then 1) and +32 the frames spent in the step, counted up by each call; step 0 ends when the word +1964 reaches the word +2976, which adds 1 to +1960 and sets +32 to 0. sub_1401F008C, the state before it, sets both to 0 when it stores 84 into g_BattleState (its own step +48 at 410), so both are 0 only on the state's first call. Seen live: about 180 calls in one battle.
- V: the restore, the fades and the music are in step 1, once +32 has reached the word +2980.
- V: the 1,024 bytes of event variables it copies back include variable 511, so a change made to it during deployment does not outlive the deployment.
- V (2026-12-26): the unit number it hands to the fade is the low byte of the list's dword; the byte behind it is 0 (0x1401F05D7).

## State touched

- Calls: [SortieConfirm_GetRow](SortieConfirm_GetRow.md), [EventVar_Read](EventVar_Read.md), [ClutFade_UnitSlot](ClutFade_UnitSlot.md), [Music_StartSceneTracks](Music_StartSceneTracks.md), [EventSlots_ResetAll](EventSlots_ResetAll.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md)
- Reads: [g_DeploymentDimmedUnitIds](../globals/g_DeploymentDimmedUnitIds.md), [g_DeploymentDimmedUnitCount](../globals/g_DeploymentDimmedUnitCount.md)

## Referenced by

- Observed behaviours: [BattleCameraGoesThroughTheEventsView](../behaviors/BattleCameraGoesThroughTheEventsView.md), [DeploymentDimmedUnitsAreSkippedByTheCursor](../behaviors/DeploymentDimmedUnitsAreSkippedByTheCursor.md), [PerUnitArraysInsideBattleObjectsAreTwentyOneWide](../behaviors/PerUnitArraysInsideBattleObjectsAreTwentyOneWide.md)

## Notes

Part read only: the notes cover the restore, the fade-back and the music restart; the other calls of the 1718-byte body (UI node states, texture and effect resets) were not read. The name is ours; the fade call is the function sheet EventFade_ApplyToUnitGroup.

## Open questions

? the rest of the body.
