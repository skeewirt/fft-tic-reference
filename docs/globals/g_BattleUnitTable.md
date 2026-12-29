# g_BattleUnitTable

- **Kind:** global
- **Address:** `0x141853CE0`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `uint8[10752]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The live battle unit table: 21 records of 512 bytes. HP, MP, tile, facing, CT and the action words are all read and written here during a battle.

## Behavior

- V: the table is live during battle (C4, C8); the battle action code reads the item id at +0x1C2 and the ability word at +0x17A.

## Referenced by

- Described by tables: [BattleUnits](../tables/BattleUnits.md)
- Observed behaviours: [BattleFacingPromptPreview](../behaviors/BattleFacingPromptPreview.md)
- Read by: [BattleMenu_BuildAbilityCommands](../functions/BattleMenu_BuildAbilityCommands.md), [BattleMenu_ConfirmListEntry](../functions/BattleMenu_ConfirmListEntry.md), [BattleMenus_ListUnits](../functions/BattleMenus_ListUnits.md), [BattleMsg_AnnounceAction](../functions/BattleMsg_AnnounceAction.md), [BattleMsg_Dispatch](../functions/BattleMsg_Dispatch.md), [BattleMsg_QueueTargetResults](../functions/BattleMsg_QueueTargetResults.md), [BattleRange_MarkAttack](../functions/BattleRange_MarkAttack.md), [BattleUnitNames_WriteList](../functions/BattleUnitNames_WriteList.md), [BattleUnit_GetControlKind](../functions/BattleUnit_GetControlKind.md), [BattleVoice_BindUnits](../functions/BattleVoice_BindUnits.md), [Battle_FindFreeTileNear](../functions/Battle_FindFreeTileNear.md), [Battle_MoveRange_Build](../functions/Battle_MoveRange_Build.md), [Battle_MoveRange_Commit](../functions/Battle_MoveRange_Commit.md), [EventUnitStatus_PutBack](../functions/EventUnitStatus_PutBack.md), [ScreenTaskSet_Start](../functions/ScreenTaskSet_Start.md), [TurnPanel_RefreshUnit](../functions/TurnPanel_RefreshUnit.md), [UnitCard_FillBattleValues](../functions/UnitCard_FillBattleValues.md), [sub_140206F90](../functions/sub_140206F90.md), [sub_14020A7F0](../functions/sub_14020A7F0.md), [sub_14020AD64](../functions/sub_14020AD64.md), [sub_14020C704](../functions/sub_14020C704.md), [sub_140210AF0](../functions/sub_140210AF0.md), [sub_140221798](../functions/sub_140221798.md)

## Open questions

None recorded.
