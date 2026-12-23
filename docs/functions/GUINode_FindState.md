# GUINode_FindState

- **Address:** `0x140409774`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `NodeState *GUINode_FindState(GUINode *node, NameKey *key)`
- **Callers:** JobTree_SetArrowState, JobTree_SetLabelState, JobTree_SetPanelRecord
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds a named state (animation/visibility group) of a node in its state vector.

## Behavior

- V: state vector at node+616..+624 (8-byte pointers), rotating start index at node+640; matches by interned id (state+8) or by string compare. Returns the state or null.

## Referenced by

- Called by: [AbilityHelp_SetCostSpeedElement](AbilityHelp_SetCostSpeedElement.md), [AbilityViewSlot_SetKind](AbilityViewSlot_SetKind.md), [AfterBattle_ShowBraveFaithWarnings](AfterBattle_ShowBraveFaithWarnings.md), [AfterBattle_ShowLeavingUnits](AfterBattle_ShowLeavingUnits.md), [BUi_CommandAddonSetListTitle](BUi_CommandAddonSetListTitle.md), [BattleLabel_ShowNumber](BattleLabel_ShowNumber.md), [BattleMsg_UnitTurnScene](BattleMsg_UnitTurnScene.md), [Battle_InitScene](Battle_InitScene.md), [Battle_TimelineFocusCamera](Battle_TimelineFocusCamera.md), [BgmMode_DrawRow](BgmMode_DrawRow.md), [ChronicleCharaList_PlayNodeState](ChronicleCharaList_PlayNodeState.md), [ChronicleCharaList_ResetNodeStates](ChronicleCharaList_ResetNodeStates.md), [ChronicleCharaList_ZoomChart](ChronicleCharaList_ZoomChart.md), [ClassicSubtitles_SetState](ClassicSubtitles_SetState.md), [ErrorBanner_Show](ErrorBanner_Show.md), [EventEndSlate_ShowTask](EventEndSlate_ShowTask.md), [EventNode_PlayShow](EventNode_PlayShow.md), [EventSubquestPanel_Run](EventSubquestPanel_Run.md), [EventWindow_LayoutBalloon](EventWindow_LayoutBalloon.md), [FacilityTop_BindNodes](FacilityTop_BindNodes.md), [GUIAddon_OnStateEvent](GUIAddon_OnStateEvent.md), [GUIComponentGauge_SetValue](GUIComponentGauge_SetValue.md), [GUIComponentGauge_Step](GUIComponentGauge_Step.md), [GUIComponentScrollBar_StepKnob](GUIComponentScrollBar_StepKnob.md), [GUIComponent_ApplyStateAnims](GUIComponent_ApplyStateAnims.md), [GUIComponent_Disable](GUIComponent_Disable.md), [GUIComponent_Enable](GUIComponent_Enable.md), [GUIComponent_OnClick](GUIComponent_OnClick.md), [GUIComponent_OnDown](GUIComponent_OnDown.md), [GUIComponent_OnFocusGained](GUIComponent_OnFocusGained.md), [GUIComponent_OnFocusLost](GUIComponent_OnFocusLost.md), [GUIComponent_OnUp](GUIComponent_OnUp.md), [GUIList_SetCount](GUIList_SetCount.md), [GUINode_ApplyStateAtFrame](GUINode_ApplyStateAtFrame.md), [GUINode_PlayCursorOutState](GUINode_PlayCursorOutState.md), [GUINode_PlayCursorOverState](GUINode_PlayCursorOverState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUINode_PlayStateAtFrameEx](GUINode_PlayStateAtFrameEx.md), [GUINode_SetCursorOverState](GUINode_SetCursorOverState.md), [GUINode_StopState](GUINode_StopState.md), [GUIWidget_Tick](GUIWidget_Tick.md), [GuideWindow_ShowPage](GuideWindow_ShowPage.md), [JobChangeAddon_FillAbilitySlot](JobChangeAddon_FillAbilitySlot.md), [JobChange_RunPreviewAnim](JobChange_RunPreviewAnim.md), [JobList_ApplyCellRecord](JobList_ApplyCellRecord.md), [JobTree_SetArrowState](JobTree_SetArrowState.md), [JobTree_SetLabelState](JobTree_SetLabelState.md), [LandscapeLabel_Show](LandscapeLabel_Show.md), [LandscapeLabel_ShowByParity](LandscapeLabel_ShowByParity.md), [Launcher_DrawControlsPage](Launcher_DrawControlsPage.md), [Launcher_DrawInfoPage](Launcher_DrawInfoPage.md), [ListRow_SetGrayout](ListRow_SetGrayout.md), [MainTab_SelectTab](MainTab_SelectTab.md), [MapTitleLabel_SetText](MapTitleLabel_SetText.md), [MenuButtonLeft_SetButtonEnabled](MenuButtonLeft_SetButtonEnabled.md), [MessageWindow_SwitchAnimationState](MessageWindow_SwitchAnimationState.md), [OpeningCredit_End](OpeningCredit_End.md), [SaveLoadList_Refresh](SaveLoadList_Refresh.md), [ShopItemList_DrawRow](ShopItemList_DrawRow.md), [SortieScreen_SetArea0Face](SortieScreen_SetArea0Face.md), [SortieScreen_SetArea1Face](SortieScreen_SetArea1Face.md), [SortieScreen_ShowAreaBoxes](SortieScreen_ShowAreaBoxes.md), [StatusScreen_SetSummary](StatusScreen_SetSummary.md), [SubtitlesTimeline_Play](SubtitlesTimeline_Play.md), [TabBar_Select](TabBar_Select.md), [TabBar_SetTable](TabBar_SetTable.md), [TabRow_OnInput](TabRow_OnInput.md), [UIAddonFFTOEvent_vfunc_2](UIAddonFFTOEvent_vfunc_2.md), [UIAddonFingerCursor_PlayDefault](UIAddonFingerCursor_PlayDefault.md), [UIAddonFingerCursor_PlayLoop](UIAddonFingerCursor_PlayLoop.md), [UIAddonFingerCursor_ResetPose](UIAddonFingerCursor_ResetPose.md), [UIAddonFingerCursor_SetPose](UIAddonFingerCursor_SetPose.md), [UIGadgetFFTOJobDetailWindow_SetJob](UIGadgetFFTOJobDetailWindow_SetJob.md), [UnitEquipPanel_Refresh](UnitEquipPanel_Refresh.md), [UnitInfoPanel_Fill](UnitInfoPanel_Fill.md), [WorldMapBaseList_SelectTab](WorldMapBaseList_SelectTab.md), [WorldMapNode_PlayTexChange](WorldMapNode_PlayTexChange.md), [WorldMapNode_SetLocationState](WorldMapNode_SetLocationState.md), [WorldMapRouteGrow_OnState](WorldMapRouteGrow_OnState.md), [WorldMapScreen_IsLocationChanging](WorldMapScreen_IsLocationChanging.md), [WorldSituationBalloon_Layout](WorldSituationBalloon_Layout.md), [ZodiacStoneBoard_Setup](ZodiacStoneBoard_Setup.md), [sub_1400F6148](sub_1400F6148.md), [sub_140107914](sub_140107914.md), [sub_1401321FC](sub_1401321FC.md), [sub_14013DD70](sub_14013DD70.md), [sub_14013F71C](sub_14013F71C.md), [sub_140141694](sub_140141694.md), [sub_1401D1E70](sub_1401D1E70.md), [sub_1402083B4](sub_1402083B4.md), [sub_1402A9C4C](sub_1402A9C4C.md), [sub_1402A9D5C](sub_1402A9D5C.md)

## Notes

The set-state idiom: FindState(node,key); state+104 = 1; GUINode_PlayState(state).

## Open questions

None recorded.
