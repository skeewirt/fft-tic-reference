# PerUnitArraysInGlobalMemoryAreTwentyOneWide

- **Kind:** observed behaviour
- **Scope:** engine (battle unit slot index)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_1403166C0](../functions/sub_1403166C0.md), [Ai_BuildUnitProfile](../functions/Ai_BuildUnitProfile.md), [SceneUnit_BuildFromQueueEntry](../functions/SceneUnit_BuildFromQueueEntry.md), [SceneUnit_RunRebuild](../functions/SceneUnit_RunRebuild.md), [SceneUnits_SaveRestore](../functions/SceneUnits_SaveRestore.md), [Battle_CommandTask](../functions/Battle_CommandTask.md), [BattleCommand_StoreCursorRow](../functions/BattleCommand_StoreCursorRow.md), [Deployment_Start](../functions/Deployment_Start.md), [Battle_TurnEngine](../functions/Battle_TurnEngine.md), [Battle_RestoreSceneVars](../functions/Battle_RestoreSceneVars.md), [BattleSpoils_Award](../functions/BattleSpoils_Award.md), [UnitWork_BuildForSlot](../functions/UnitWork_BuildForSlot.md), [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [g_AiKeptUnits](../globals/g_AiKeptUnits.md), [g_AiPlanTargetUnits](../globals/g_AiPlanTargetUnits.md), [g_AiUnitNumber](../globals/g_AiUnitNumber.md), [g_AiUnitProfiles](../globals/g_AiUnitProfiles.md), [g_UnitLookPoolIndex](../globals/g_UnitLookPoolIndex.md), [g_UnitSceneSlotIndex](../globals/g_UnitSceneSlotIndex.md), [g_BattleMenuCursorMemory](../globals/g_BattleMenuCursorMemory.md), [g_DeploymentDimmedUnitIds](../globals/g_DeploymentDimmedUnitIds.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The arrays in fixed memory that are indexed by a battle slot have room for the 21 records of the unit table and, with few exceptions, other data right after them.

## Behavior

- V: the unit table: 21 records of 512 bytes, 0x141853CE0..0x1418566E0. The next byte belongs to other live globals (the dword at 0x1418566E0 is a per-frame peak value that sub_140210AF0 keeps).
- V: AI data, one byte per slot: kept units 0x141872318, plan targets 0x14187232D, their saved copy 0x141872342, the units marked in a trial 0x1418724B8, the AI number 0x141873038 and the mode override 0x14187304D (reached as number + 21). The unit profiles 0x141872ED8 are 21 x 16 bytes. Each is followed by other AI data. The AI's tables by AI number hold 16 entries (TheAiHandlesSixteenUnitsOnTheField).
- V: g_UnitLookPoolIndex 0x140822D58 (21 dwords), then g_UnitSceneSlotIndex 0x140822DAC (21 dwords), then the saved copy of the look pool at 0x140822E00.
- V: battle menu memory, 21 x 17 bytes each: tbl_UiUnitMenuMemory 0x1407DD1E0 (three spare bytes, then a pointer at 0x1407DD348; Battle_CommandTask resets one unit's 17 bytes with no range check, 0x140202C10) and g_BattleMenuCursorMemory 0x1408BA0D0 (a window rectangle from 0x1408BA238). Byte 2 of the second is also read and written by sub_1402EB408.
- V: the copy of the KO counts used by the battle capture: 21 entries of 18 bytes at 0x1437A05F0 (the first dword of each is the count).
- V: deployment's dimmed unit ids: 21 dwords at 0x1437A02D0; another system's dword follows at 0x1437A0324.
- V: the turn engine's per-slot bytes (countdown results waiting, mimics still to copy an action): 21 at 0x1437A5BE0, saved in the battle capture.
- V: each record's slot byte as it was at a mid-battle resume: 21 bytes at 0x143791D50 (Battle_RestoreSceneVars writes, Battle_PlaceEntryUnits reads); 3 bytes before the next referenced data.
- V: items won in a battle: 21 words at 0x14376CEE0, then their count byte at 0x14376CF0A.
- V: the battle's unit list for the menus: 21 records of 640 bytes at 0x143C46770, 21 pointers at 0x141D3A630 and the sort order words at 0x143C46740 (their count at 0x143C4676C leaves room for 22).
- V: some event arrays are indexed by the drawing slot, not the record, and are 21 wide as well: 7 bytes per slot at 0x142FEC580 and a word per slot at 0x142FEC620 and 0x142FEC650.

## Open questions

None recorded.
