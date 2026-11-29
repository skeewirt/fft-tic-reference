# NxdTable_GetRowById

- **Address:** `0x1403D3AE8`
- **Area:** [Data access](../areas/data.md)
- **Prototype:** `__int64 NxdTable_GetRowById(NxdTable *table, unsigned int id, ...)`
- **Callers:** JobTable_GetRow, AbilityTable_GetRow, ItemTable_GetRow, JobCommandTable_GetRow, Icon_FormatPath, UITable_GetRowByKey, JobTree_FillJobRecords, GuiImage_SetIconById and ~250 more
- **Callees:** NxdTable_GetEntryByIndex, NxdTable_BinarySearchRow, NxdTable_GetEntryByKeyIndex, NxdTable_GetEntryByKeysIndex3

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The generic row lookup of a loaded Nxd table by id: used by JobTable_GetRow, AbilityTable_GetRow, ItemTable_GetRow, JobCommandTable_GetRow, Icon_FormatPath and over 250 other readers.

## Behavior

- V: mode = *(qword *)(table+56); 0 returns 0. Mode 1: when byte +65 is set and id is in [dword +68, dword +72] the row comes from sub_1403D3BE4; when +65 is clear and the dense cache pointer +24 is 0 the binary search sub_1403D4278(*(table+16), 0, *(table+40), id) runs; with a cache, id in [+68, +72] indexes the cache (*(qword *)(cache + 8 * (id - dword +68))), else 0.
- V: mode 2 calls NxdTable_GetEntryByKeyIndex(table, id, 0) (the first row of set id), any other mode NxdTable_GetEntryByKeysIndex3(table, id, 0, 0) (the first leaf of child (id, 0)).

## State touched

- Calls: [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdTable_BinarySearchRow](NxdTable_BinarySearchRow.md), [NxdTable_GetEntryByKeyIndex](NxdTable_GetEntryByKeyIndex.md), [NxdTable_GetEntryByKeysIndex3](NxdTable_GetEntryByKeysIndex3.md)

## Referenced by

- Appears in flows: [NxdTableLoad](../flows/NxdTableLoad.md)
- Called by: [AchievementOtherJournal_Match](AchievementOtherJournal_Match.md), [AchievementOtherNovel_Match](AchievementOtherNovel_Match.md), [Achievement_CounterReached](Achievement_CounterReached.md), [Achievement_LookupTelemetryRow](Achievement_LookupTelemetryRow.md), [Achievement_RowExists](Achievement_RowExists.md), [ActiveUnit_OverheadMark](ActiveUnit_OverheadMark.md), [BattleFormation_DrawUnits](BattleFormation_DrawUnits.md), [BattleLabel_ShowReactionSignal](BattleLabel_ShowReactionSignal.md), [BattleLabel_ShowStatusSignal](BattleLabel_ShowStatusSignal.md), [BattleMsg_ResolveEntry](BattleMsg_ResolveEntry.md), [BattleObjective_ShowsTarget](BattleObjective_ShowsTarget.md), [BattleSpoils_Collect](BattleSpoils_Collect.md), [BattleVoiceGroupRate_Chance](BattleVoiceGroupRate_Chance.md), [BattleVoice_IsSuppressed](BattleVoice_IsSuppressed.md), [BattleVoice_ResolveLine](BattleVoice_ResolveLine.md), [BattleVoice_RollAndPlay](BattleVoice_RollAndPlay.md), [BattleVoice_SetPattern](BattleVoice_SetPattern.md), [BattleVoice_UsesRows2And3](BattleVoice_UsesRows2And3.md), [Battle_AwardUnitJp](Battle_AwardUnitJp.md), [Battle_ScaleByDifficulty](Battle_ScaleByDifficulty.md), [BgmMode_BuildLists](BgmMode_BuildLists.md), [BgmMode_DrawRow](BgmMode_DrawRow.md), [BgmMode_PlaySelected](BgmMode_PlaySelected.md), [BonusEntitlement_IsOwned](BonusEntitlement_IsOwned.md), [CMesId_GetText](CMesId_GetText.md), [CMesId_IsErrorBanner](CMesId_IsErrorBanner.md), [CharaName_GetDisplayName](CharaName_GetDisplayName.md), [CharaRender_LoadMapLights](CharaRender_LoadMapLights.md), [CreditRoll_Step](CreditRoll_Step.md), [CursorUnit_TopPoint](CursorUnit_TopPoint.md), [Deployment_LoadAreaPlacement](Deployment_LoadAreaPlacement.md), [EffectNxd_DepthBiasFloat](EffectNxd_DepthBiasFloat.md), [EffectNxd_HasFlag24](EffectNxd_HasFlag24.md), [EffectNxd_HasFlag25](EffectNxd_HasFlag25.md), [EffectNxd_HasFlag28](EffectNxd_HasFlag28.md), [EffectNxd_LoadRow](EffectNxd_LoadRow.md), [Effect_TintByNxdScale](Effect_TintByNxdScale.md), [EquipDetail_BuildCategoryLines](EquipDetail_BuildCategoryLines.md), [EventControl_ApplyCarry](EventControl_ApplyCarry.md), [EventControl_PausedTick](EventControl_PausedTick.md), [EventId_TestByte27](EventId_TestByte27.md), [Guide_GetEntry](Guide_GetEntry.md), [ItemTable_GetName](ItemTable_GetName.md), [ItemTable_GetRowById](ItemTable_GetRowById.md), [Item_IsOwned](Item_IsOwned.md), [JournalDetail_Fill](JournalDetail_Fill.md), [JournalReplay_StartEvent](JournalReplay_StartEvent.md), [JournalReplay_StartMovie](JournalReplay_StartMovie.md), [Launcher_FillControls](Launcher_FillControls.md), [LoreDictionary_GetAffiliationIconId](LoreDictionary_GetAffiliationIconId.md), [MapAnim_ReadRows](MapAnim_ReadRows.md), [MapBlock_RunCommand](MapBlock_RunCommand.md), [MapMesh_ApplyPolygonRows](MapMesh_ApplyPolygonRows.md), [MapMesh_InitNodeFlags](MapMesh_InitNodeFlags.md), [MapRenderer_ApplyMapRow](MapRenderer_ApplyMapRow.md), [MapRow_SelectVariation](MapRow_SelectVariation.md), [MapTitle_SetFromMapId](MapTitle_SetFromMapId.md), [Movie_Start](Movie_Start.md), [Novel_GetPageText](Novel_GetPageText.md), [OverrideEntry_FillUnitEntry](OverrideEntry_FillUnitEntry.md), [PauseManager_Tick](PauseManager_Tick.md), [PlaceName_GetText](PlaceName_GetText.md), [PoachTable_GetRowById](PoachTable_GetRowById.md), [SaveLoadList_FillItem](SaveLoadList_FillItem.md), [ScenarioSetup_ApplyRecord](ScenarioSetup_ApplyRecord.md), [SceneUnit_BuildFromQueueEntry](SceneUnit_BuildFromQueueEntry.md), [Scene_StartMusic](Scene_StartMusic.md), [SettlementEvent_EvaluateConditions](SettlementEvent_EvaluateConditions.md), [ShopEntry_Fill](ShopEntry_Fill.md), [Shop_GetUiRowId](Shop_GetUiRowId.md), [StatusScreen_SetCaption](StatusScreen_SetCaption.md), [StatusScreen_SetEntry](StatusScreen_SetEntry.md), [StatusVoice_CacheLines](StatusVoice_CacheLines.md), [StatusVoice_SpeakEvent](StatusVoice_SpeakEvent.md), [Status_ListCategory](Status_ListCategory.md), [Status_ListSortKey](Status_ListSortKey.md), [TileCursor_Draw](TileCursor_Draw.md), [UnitList_Compare](UnitList_Compare.md), [UnitList_SortKey](UnitList_SortKey.md), [UnitPanel_SetSignalList](UnitPanel_SetSignalList.md), [Unit_GetVoicePatternId](Unit_GetVoicePatternId.md), [Unit_MouseHitTest](Unit_MouseHitTest.md), [Unit_ReactionVoiceAllowed](Unit_ReactionVoiceAllowed.md), [Unit_ScreenSpan](Unit_ScreenSpan.md), [sub_14016E7F4](sub_14016E7F4.md), [sub_14016FFC8](sub_14016FFC8.md), [sub_1401D9174](sub_1401D9174.md), [sub_14020261C](sub_14020261C.md), [sub_140217A7C](sub_140217A7C.md), [sub_14028A8B0](sub_14028A8B0.md), [sub_14028B180](sub_14028B180.md), [sub_14028B354](sub_14028B354.md), [sub_1402B89F8](sub_1402B89F8.md), [sub_1402C1628](sub_1402C1628.md), [sub_1402C6514](sub_1402C6514.md), [sub_1402C72B8](sub_1402C72B8.md), [sub_14036E5DC](sub_14036E5DC.md)
- Observed behaviours: [CharShapeRowMissingFaultsTheFormation](../behaviors/CharShapeRowMissingFaultsTheFormation.md), [EnhancedBattleMapFilesAreNamedByMapId](../behaviors/EnhancedBattleMapFilesAreNamedByMapId.md)
- Reads file formats: [NxdSingleKeyHeader](../formats/NxdSingleKeyHeader.md), [NxdSingleKeyRows](../formats/NxdSingleKeyRows.md)
- Reads tables: [Ability](../tables/Ability.md), [C_Mes_Id_Sample](../tables/C_Mes_Id_Sample.md), [Item](../tables/Item.md), [Job](../tables/Job.md), [JobCommand](../tables/JobCommand.md), [PoachItem](../tables/PoachItem.md)

## Notes

The name is ours (IDB: sub_1403D3AE8). The mode is the file's header byte 8: 1 single, 2 double, 3 triple keyed (formats NxdSingleKeyHeader, NxdMultiKeyIndex).

## Open questions

? what +65 (range-dense flag) is exactly and who builds the dense cache at +24.
