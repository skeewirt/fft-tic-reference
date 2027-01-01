# GUINode_StopState

- **Address:** `0x140409ECC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GUINode_StopState(GUINode *node, NameKey *key)`
- **Callers:** JobTree_Set*State, JobTree_SetPanelRecord
- **Callees:** GUINode_FindState, GUINode_FindDescendant

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stops a named state (+104 = 0, clears timers and flags) and recursively stops the nested states of kind 5.

## Behavior

- V: FindState, then zero +76/+80/+84/+104..+110; for each 64-byte entry in the state's child list (+176..+184) of type 5, look the child node up and stop it.

## State touched

- Calls: [GUINode_FindState](GUINode_FindState.md), [GUINode_FindDescendant](GUINode_FindDescendant.md)

## Referenced by

- Called by: [AbilityCard_ShowCommand](AbilityCard_ShowCommand.md), [AbilityHelp_SetCostSpeedElement](AbilityHelp_SetCostSpeedElement.md), [BUi_CommandAddonSetListTitle](BUi_CommandAddonSetListTitle.md), [BattleMsg_UnitTurnScene](BattleMsg_UnitTurnScene.md), [Battle_InitScene](Battle_InitScene.md), [BookShelf_ShowBook](BookShelf_ShowBook.md), [ChronicleCharaList_PlayNodeState](ChronicleCharaList_PlayNodeState.md), [ChronicleCharaList_ResetNodeStates](ChronicleCharaList_ResetNodeStates.md), [ChronicleCharaList_ZoomChart](ChronicleCharaList_ZoomChart.md), [FaceWidget_SetFace](FaceWidget_SetFace.md), [GUIComponentList_LayoutSlots](GUIComponentList_LayoutSlots.md), [GUIComponent_Disable](GUIComponent_Disable.md), [GUIComponent_Enable](GUIComponent_Enable.md), [GUIComponent_OnDown](GUIComponent_OnDown.md), [GUIComponent_OnFocusGained](GUIComponent_OnFocusGained.md), [GUIComponent_OnFocusLost](GUIComponent_OnFocusLost.md), [GUIComponent_OnUp](GUIComponent_OnUp.md), [GUIComponent_StopAllStates](GUIComponent_StopAllStates.md), [GUIList_SetCount](GUIList_SetCount.md), [GUINode_PlayCursorOutState](GUINode_PlayCursorOutState.md), [GUINode_PlayCursorOverState](GUINode_PlayCursorOverState.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md), [GUINode_SetCursorOverState](GUINode_SetCursorOverState.md), [GUINode_UpdateStates](GUINode_UpdateStates.md), [GUITabButton_Deselect](GUITabButton_Deselect.md), [GUITabButton_Select](GUITabButton_Select.md), [GUIWidget_Hide](GUIWidget_Hide.md), [GUIWidget_Show](GUIWidget_Show.md), [JobList_ApplyCellRecord](JobList_ApplyCellRecord.md), [JobTree_SetArrowState](JobTree_SetArrowState.md), [JobTree_SetLabelState](JobTree_SetLabelState.md), [LandscapeLabel_ShowByParity](LandscapeLabel_ShowByParity.md), [Launcher_DrawControlsPage](Launcher_DrawControlsPage.md), [Launcher_DrawInfoPage](Launcher_DrawInfoPage.md), [ListRow_SetGrayout](ListRow_SetGrayout.md), [MainTab_SelectTab](MainTab_SelectTab.md), [MapTitleLabel_SetText](MapTitleLabel_SetText.md), [MenuButtonLeft_SetButtonEnabled](MenuButtonLeft_SetButtonEnabled.md), [MenuButtonLeft_SetFocus](MenuButtonLeft_SetFocus.md), [OpeningCredit_End](OpeningCredit_End.md), [ShopItemList_DrawRow](ShopItemList_DrawRow.md), [SortieScreen_SetArea0Face](SortieScreen_SetArea0Face.md), [SortieScreen_SetArea1Face](SortieScreen_SetArea1Face.md), [StatusScreen_DrawLists](StatusScreen_DrawLists.md), [StatusScreen_SetSummary](StatusScreen_SetSummary.md), [TabBar_ClearClick](TabBar_ClearClick.md), [TabBar_Select](TabBar_Select.md), [TabBar_SetTable](TabBar_SetTable.md), [TavernRumours_FillRow](TavernRumours_FillRow.md), [TurnRow_Refresh](TurnRow_Refresh.md), [UIAddonFingerCursor_ResetPose](UIAddonFingerCursor_ResetPose.md), [UIGadgetFFTOJobDetailWindow_SetJob](UIGadgetFFTOJobDetailWindow_SetJob.md), [UnitCard_ShowChangedParams](UnitCard_ShowChangedParams.md), [UnitEquipPanel_Refresh](UnitEquipPanel_Refresh.md), [UnitInfoPanel_Fill](UnitInfoPanel_Fill.md), [UnitTag_LightOff](UnitTag_LightOff.md), [UnitTag_LightOn](UnitTag_LightOn.md), [UnitTags_ResetAll](UnitTags_ResetAll.md), [WorldMapBaseList_SelectTab](WorldMapBaseList_SelectTab.md), [WorldMapNode_SetLocationState](WorldMapNode_SetLocationState.md), [WorldMapRoute_SetGrey](WorldMapRoute_SetGrey.md), [ZodiacStoneBoard_Setup](ZodiacStoneBoard_Setup.md), [sub_1400F6148](sub_1400F6148.md), [sub_140107914](sub_140107914.md), [sub_1401319FC](sub_1401319FC.md), [sub_14013DD70](sub_14013DD70.md), [sub_14029BCD4](sub_14029BCD4.md), [sub_1402A9C4C](sub_1402A9C4C.md), [sub_1402A9D5C](sub_1402A9D5C.md)

## Open questions

None recorded.
