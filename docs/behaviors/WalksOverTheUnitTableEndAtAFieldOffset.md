# WalksOverTheUnitTableEndAtAFieldOffset

- **Kind:** observed behaviour
- **Scope:** engine (battle unit table)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_PlaceEntryUnits](../functions/Battle_PlaceEntryUnits.md), [Unit_FindByCharacter](../functions/Unit_FindByCharacter.md), [TurnList_Build](../functions/TurnList_Build.md), [Battle_TurnEngine](../functions/Battle_TurnEngine.md), [Battle_RestoreSceneVars](../functions/Battle_RestoreSceneVars.md), [Ai_UnitTurnStep](../functions/Ai_UnitTurnStep.md), [Ai_RestoreTrialUnits](../functions/Ai_RestoreTrialUnits.md), [Ai_SaveTrialUnits](../functions/Ai_SaveTrialUnits.md), [Battle_AITurnRun](../functions/Battle_AITurnRun.md), [Ai_BuildTargetTileMasks](../functions/Ai_BuildTargetTileMasks.md), [Ai_TileAllowsChosenAction](../functions/Ai_TileAllowsChosenAction.md), [Battle_IsTileOccupied](../functions/Battle_IsTileOccupied.md), [ScenePreview_FindEntry](../functions/ScenePreview_FindEntry.md), [sub_14030CD08](../functions/sub_14030CD08.md), [SceneUnit_BuildFromQueueEntry](../functions/SceneUnit_BuildFromQueueEntry.md), [Battle_CheckOutcome](../functions/Battle_CheckOutcome.md), [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A loop over one field of all 21 unit records stops at the table's end (0x1418566E0) plus that field's offset, so the table's size is in many different addresses, most of them inside the live globals that follow the table.

## Behavior

- V: end + 0: Battle_PlaceEntryUnits, Unit_FindByCharacter, TurnList_Build, Battle_TurnEngine (two loops), sub_14030DC34.
- V: end + 1: Battle_RestoreSceneVars, sub_140304B48 (the clear of all records), Ai_UnitTurnStep, Battle_TurnEngine. End + 5: Ai_RestoreTrialUnits. End + 6: Item_CountOwnedAndEquipped. End + 0x1A: Battle_AITurnRun.
- V: end + 0x41: Battle_TurnEngine. + 0x4F: sub_14030EE00. + 0x50: Ai_BuildTargetTileMasks. + 0x61: Battle_IsTileOccupied, Battle_TurnEngine. + 0x75: Ai_SaveTrialUnits. + 0x9B: Ai_TileAllowsChosenAction, Ai_BuildTargetTileMasks.
- V: end + 0x18D: Battle_TurnEngine. + 0x191: ScenePreview_FindEntry. + 0x1B5: Unit_FindByCharacter. + 0x1B8: Battle_TurnEngine. + 0x1BB: sub_14030CD08. + 0x1BE: Battle_TurnEngine. + 0x1ED: SceneUnit_BuildFromQueueEntry. + 0x1EE: Battle_CheckOutcome.
- V: these are the walks whose end is written as an address. Other loops over the table count to 21 or compare an offset with 0x2A00 and name no end address.

## Open questions

None recorded.
