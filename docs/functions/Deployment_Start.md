# Deployment_Start

- **Address:** `0x1401EE9B4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void *Deployment_Start(int64_t window)`
- **Callers:** sub_140210AF0
- **Callees:** SortieConfirm_GetRow, Deployment_LoadAreaPlacement, Deployment_FindFreeCell, BattleCamera_SnapForCursorTile, SceneUnit_SyncControlFlag, SceneUnit_RequestMotion, EventSlots_ResetAll, SeadEvent_Switch

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Begins the deployment state (battle state 83): keeps the scene's variables and the view, lists the units to be dimmed, and puts the camera over the first free cell of the deployment area.

## Behavior

- V: fills dword_1437A02D0 with -1, then for each of the 21 battle units whose dword +504 has bit 1 (0x2) stores the unit's byte +401 at the next index and counts them in dword_1437A019C.
- V: the same function copies 8 blocks of 128 bytes from unk_140D40060 into the window object.
- V: sets g_BattleState to 83 (the deployment state, in which Battle_AddJoinedUnit may use records 0..15).
- V: it is the deployment setup: for each record 0..20 (unless event variable 50 passes sub_1400FB65C(3, ...)) it keeps the slot byte and the drawn unit (SceneObject_FindByUnitIndex) in a 24-byte entry at window +2440 + 24 x record and sets the slot byte to 0xFF, so during deployment every record, the battle's own units included, reads as free to Battle_AddJoinedUnit's search (seen live 2026-11-22: with a battle unit in record 16, the first placement took record 16).
- V: clears window +0x18 (the joined unit's drawn unit, which Battle_JoinUnitAndLoad sets) to 0.
- V: the list dword_1437A02D0 of unit ids (+401) of the units with +504 bit 1 is read by sub_140210AF0 (state 83: the darkening fade) and by Deployment_Finish (state 84: the fade back); the function is the deployment setup (it sets g_BattleState = 83 and builds the area cells).
- V: it keeps the cursor's tile at window +1128..+1136 and the point looked at at +1140..+1148; Deployment_Finish puts them back, and the 256 scene variables too.
- V: the point looked at becomes the middle of the free cell Deployment_FindFreeCell gives (114,688 a tile, plus half of one), then BattleCamera_SnapForCursorTile may turn the camera by a quarter so that the cell is not hidden. Which side the camera stands on is not set here: it is the one it has. Only the angle down is set, to 448, the steeper view of the deployment screen.
- V: clears bits 5 and 6 of byte 5 of all 512 tile records.

## State touched

- Calls: [SortieConfirm_GetRow](SortieConfirm_GetRow.md), [Deployment_LoadAreaPlacement](Deployment_LoadAreaPlacement.md), [Deployment_FindFreeCell](Deployment_FindFreeCell.md), [BattleCamera_SnapForCursorTile](BattleCamera_SnapForCursorTile.md), [SceneUnit_SyncControlFlag](SceneUnit_SyncControlFlag.md), [SceneUnit_RequestMotion](SceneUnit_RequestMotion.md), [EventSlots_ResetAll](EventSlots_ResetAll.md), [SeadEvent_Switch](SeadEvent_Switch.md)
- Writes: [g_DeploymentDimmedUnitIds](../globals/g_DeploymentDimmedUnitIds.md), [g_DeploymentDimmedUnitCount](../globals/g_DeploymentDimmedUnitCount.md)

## Referenced by

- Observed behaviours: [BattleCameraGoesThroughTheEventsView](../behaviors/BattleCameraGoesThroughTheEventsView.md), [BattleRetriesRestoreTheirOwnCapture](../behaviors/BattleRetriesRestoreTheirOwnCapture.md), [DeploymentDimmedUnitsAreSkippedByTheCursor](../behaviors/DeploymentDimmedUnitsAreSkippedByTheCursor.md), [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md), [PerUnitArraysInsideBattleObjectsAreTwentyOneWide](../behaviors/PerUnitArraysInsideBattleObjectsAreTwentyOneWide.md), [UnitEventFlagWord](../behaviors/UnitEventFlagWord.md)

## Notes

Name is ours. Byte +401 is the unit's slot override (spawn entry +0x20). The rest of its 1,827 bytes sets the screen's own fields and its interface nodes; read only so far.

## Open questions

None recorded.
