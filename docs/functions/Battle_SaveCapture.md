# Battle_SaveCapture

- **Address:** `0x1402CDBC4`
- **Area:** [Save data](../areas/save-data.md)
- **Prototype:** `void Battle_SaveCapture(int mode)`
- **Callers:** sub_140210AF0
- **Callees:** SceneVar_Read, memmove, sub_140302D60, sub_140243A60, sub_1401D46B0, sub_14002630C, sub_140226C2C, sub_14030D740, Battle_SnapshotLiveState, sub_140327004, SaveWork_CopyErrandState, BattleCapture_CopyFaceValues, sub_1402CD788, sub_14041FAE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Captures the battle state into the autosave battle payload: the scene variables, the five memory blocks A..E, the live item and unit state and the item order record.

## Behavior

- V: it stores the mode argument in the save manager field at 0x141D3B9C8+? and reads the scene variables it needs.
- V: the five memory blocks it copies are the event-script buffer at 0x140D3CD50, the second block at 0x140D3F950, the map cell block at 0x140D8DCB0, the nine scene-task slots at 0x14114B150 and the current action block at 0x1418716A0.
- V: the memmove sizes are 0x2800 (event script), 0x6EE, 0x2A00 (the 21 unit records), 0x1000 (map tiles), 0xBB8, 0x2850, 0x5E8, 0x1320, 0x3480 (the 21 unit list records), 0x8980 (party records) and 0x19D0 (the AI block at 0x1418716A0); SceneUnits_SaveRestore and EventState_SaveRestore add the drawing units and the event state. An earlier list was short and gave 0x28 for the AI block.
- V: Battle_SnapshotLiveState captures the item stores and the unit save table under the same call.
- V: SaveWork_CopyErrandState copies the errand and status state into the payload.
- V: sub_140327004 copies the item order record in the capture direction.
- V: the routine writes 127 fields in all and is the only producer of the battle payload.
- I: the sparse copy is a memory capture rather than a field-by-field serialiser, because whole buffers are moved verbatim.
- ?: the mode argument meaning; only its store was seen.
- V (2026-12-26): it runs in the battle states 74 (after Commence) and 75 (a turn begins) only, never between an action's result and its end (states 43 to 47). The drawing objects are copied with their result records, so the last action's target count and list go with them.
- V (2026-12-26): the dword 0x142FF9E38 holds what is to be done with the capture: 0x14 after the call in state 74 (0x1402131EC), 2 after the one in state 75 (0x140213366), 1 while the payload is being made from it (sub_14025724C), 0 when that is done (0x1402563F2 in Boot_UpdateVideo). The call in state 75 is made only while it is 0, so one turn's capture is not written over before it is packed.
- V (seen live 2026-12-27): one autosave a turn: after an action that left the unit its turn the command menu came back, and the save list still held only the entry of the turn's start.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [sub_140243A60](sub_140243A60.md), [Battle_SnapshotLiveState](Battle_SnapshotLiveState.md), [sub_140327004](sub_140327004.md), [SaveWork_CopyErrandState](SaveWork_CopyErrandState.md), [BattleCapture_CopyFaceValues](BattleCapture_CopyFaceValues.md)
- Reads: [g_CurrentActionBlock](../globals/g_CurrentActionBlock.md)

## Referenced by

- Observed behaviours: [BattleCaptureKeepsTheFirst512Tiles](../behaviors/BattleCaptureKeepsTheFirst512Tiles.md), [BattleMapHoldsTwoLevelsOf256Tiles](../behaviors/BattleMapHoldsTwoLevelsOf256Tiles.md), [BattleRetriesRestoreTheirOwnCapture](../behaviors/BattleRetriesRestoreTheirOwnCapture.md), [EventIdRowOfTheCurrentEventIsReadWithoutANullTestWhenSkipping](../behaviors/EventIdRowOfTheCurrentEventIsReadWithoutANullTestWhenSkipping.md), [HiddenTileRowFollowsTheLoadedMap](../behaviors/HiddenTileRowFollowsTheLoadedMap.md), [ResumedBattleRestoresUnitRecordsWithoutUnpack](../behaviors/ResumedBattleRestoresUnitRecordsWithoutUnpack.md), [ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture](../behaviors/ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture.md), [StatusLoopsInflictCopyAndBattleTableLifetime](../behaviors/StatusLoopsInflictCopyAndBattleTableLifetime.md), [TheAiHandlesSixteenUnitsOnTheField](../behaviors/TheAiHandlesSixteenUnitsOnTheField.md), [TheBattleCaptureCopiesFixedCounts](../behaviors/TheBattleCaptureCopiesFixedCounts.md), [TheBattleSnapshotIsWrittenByTheCaptureAndTheLoad](../behaviors/TheBattleSnapshotIsWrittenByTheCaptureAndTheLoad.md), [TileMarkObjectLayout](../behaviors/TileMarkObjectLayout.md), [TrackedDateCountersAreCopiedBySixteenByteMovesInFiveSequences](../behaviors/TrackedDateCountersAreCopiedBySixteenByteMovesInFiveSequences.md)

## Notes

Whole function read (2561 bytes). It captures five blocks of fixed sizes.

## Open questions

None recorded.
