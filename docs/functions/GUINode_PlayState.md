# GUINode_PlayState

- **Address:** `0x1404000D8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GUINode_PlayState(NodeState *state)`
- **Callers:** JobTree_Set*State, JobTree_SetPanelRecord, GUINode_PlayStateAtFrame, GUINode_PlayStateAtFrameEx, GUIAddon_OnStateEvent, UIAddonFingerCursor_PlayLoop, the finger cursor pose functions
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts a state: resets its time, sets the running flags (+105/+106) and the 60 fps frame time.

## Behavior

- V: byte +107 (paused) is read and cleared. When it was set, nothing else happens: a paused state keeps its clock and only the pause is lifted.
- V: otherwise time +76 = 0, frame +80 = 0, previous frame +84 = 0, +105 = 1 (running), +106 = 1 (dirty / restarted), +110 = 0 (hold). When the loop range start +92 is below its end +96, the frame is then set to (float)+92 and the time to +92 / 60.0 (the state starts inside its range).
- V: it does not touch +104 (enabled), +108 (loop) or +72 (rate): callers set +104 = 1 first, and UIAddonFingerCursor_PlayLoop sets +108 = 1.
- V: nothing is applied to the nodes here.
- I: the first application happens in the next component update, after GUINodeState_Advance has moved the frame by one tick, so the first applied frame is about 1 (one tick of 60 fps frames), not 0.
- V: sets the state's +105 / +106 to 1 (running), time 0 (or the start frame / 60 when +92 < +96).

## State touched

- Reads: [GUINodeState.paused](../structs/GUINodeState.md#paused), [GUINodeState.range_start](../structs/GUINodeState.md#range_start), [GUINodeState.range_end](../structs/GUINodeState.md#range_end)
- Writes: [GUINodeState.paused](../structs/GUINodeState.md#paused), [GUINodeState.time](../structs/GUINodeState.md#time), [GUINodeState.frame](../structs/GUINodeState.md#frame), [GUINodeState.prev_frame](../structs/GUINodeState.md#prev_frame), [GUINodeState.running](../structs/GUINodeState.md#running), [GUINodeState.dirty](../structs/GUINodeState.md#dirty), [GUINodeState.hold](../structs/GUINodeState.md#hold)

## Referenced by

- Called by: [AbilityHelp_SetCostSpeedElement](AbilityHelp_SetCostSpeedElement.md), [AbilityViewSlot_SetKind](AbilityViewSlot_SetKind.md), [AfterBattle_ShowBraveFaithWarnings](AfterBattle_ShowBraveFaithWarnings.md), [AfterBattle_ShowLeavingUnits](AfterBattle_ShowLeavingUnits.md), [BUi_CommandAddonSetListTitle](BUi_CommandAddonSetListTitle.md), [BattleDialog_Place](BattleDialog_Place.md), [BattleJoinAddon_Show](BattleJoinAddon_Show.md), [BattleLabel_ShowNumber](BattleLabel_ShowNumber.md), [Battle_InitScene](Battle_InitScene.md), [BgmMode_DrawRow](BgmMode_DrawRow.md), [BookShelf_Fill](BookShelf_Fill.md), [BookShelf_RefreshBookmarks](BookShelf_RefreshBookmarks.md), [BookShelf_ShowBook](BookShelf_ShowBook.md), [ChronicleCharaList_PlayNodeState](ChronicleCharaList_PlayNodeState.md), [ChronicleCharaList_ResetNodeStates](ChronicleCharaList_ResetNodeStates.md), [ChronicleCharaList_ZoomChart](ChronicleCharaList_ZoomChart.md), [ChronicleTimeline_LayoutChapters](ChronicleTimeline_LayoutChapters.md), [ClassicSubtitles_SetState](ClassicSubtitles_SetState.md), [CollectionList_DrawRow](CollectionList_DrawRow.md), [ErrorBanner_Show](ErrorBanner_Show.md), [EventEndSlate_ShowTask](EventEndSlate_ShowTask.md), [EventNode_PlayShow](EventNode_PlayShow.md), [EventWindow_LayoutBalloon](EventWindow_LayoutBalloon.md), [FacilityTop_BindNodes](FacilityTop_BindNodes.md), [GUIAddon_OnStateEvent](GUIAddon_OnStateEvent.md), [GUIComponent_Disable](GUIComponent_Disable.md), [GUIComponent_Enable](GUIComponent_Enable.md), [GUIComponent_OnClick](GUIComponent_OnClick.md), [GUIComponent_OnDown](GUIComponent_OnDown.md), [GUIComponent_OnFocusGained](GUIComponent_OnFocusGained.md), [GUIComponent_OnFocusLost](GUIComponent_OnFocusLost.md), [GUIComponent_OnUp](GUIComponent_OnUp.md), [GUIList_SetCount](GUIList_SetCount.md), [GUINode_PlayCursorOutState](GUINode_PlayCursorOutState.md), [GUINode_PlayCursorOverState](GUINode_PlayCursorOverState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUINode_PlayStateAtFrameEx](GUINode_PlayStateAtFrameEx.md), [GUINode_SetCursorOverState](GUINode_SetCursorOverState.md), [GlossaryDetail_Fill](GlossaryDetail_Fill.md), [GlossaryList_DrawRow](GlossaryList_DrawRow.md), [GuideList_DrawRow](GuideList_DrawRow.md), [GuideWindow_ShowPage](GuideWindow_ShowPage.md), [JobChangeAddon_FillAbilitySlot](JobChangeAddon_FillAbilitySlot.md), [JobList_ApplyCellRecord](JobList_ApplyCellRecord.md), [JobTree_SetArrowState](JobTree_SetArrowState.md), [JobTree_SetLabelState](JobTree_SetLabelState.md), [JournalDetail_Fill](JournalDetail_Fill.md), [JournalList_DrawRow](JournalList_DrawRow.md), [LandscapeLabel_Show](LandscapeLabel_Show.md), [LandscapeLabel_ShowByParity](LandscapeLabel_ShowByParity.md), [Launcher_DrawControlsPage](Launcher_DrawControlsPage.md), [Launcher_DrawInfoPage](Launcher_DrawInfoPage.md), [ListRow_SetGrayout](ListRow_SetGrayout.md), [MainTab_SelectTab](MainTab_SelectTab.md), [MapTitleLabel_SetText](MapTitleLabel_SetText.md), [MenuButtonLeft_SetButtonEnabled](MenuButtonLeft_SetButtonEnabled.md), [NovelScreen_ShowBook](NovelScreen_ShowBook.md), [ObjectiveBanner_ShowText](ObjectiveBanner_ShowText.md), [OpeningCredit_End](OpeningCredit_End.md), [PlaceCaption_Play](PlaceCaption_Play.md), [PlaceCaption_SetOneLine](PlaceCaption_SetOneLine.md), [PlaceCaption_SetTwoLines](PlaceCaption_SetTwoLines.md), [RumourList_OnInput](RumourList_OnInput.md), [SaveLoadList_Refresh](SaveLoadList_Refresh.md), [ShopItemList_DrawRow](ShopItemList_DrawRow.md), [SortieScreen_SetArea0Face](SortieScreen_SetArea0Face.md), [SortieScreen_SetArea1Face](SortieScreen_SetArea1Face.md), [SortieScreen_ShowAreaBoxes](SortieScreen_ShowAreaBoxes.md), [StatusScreen_SetSummary](StatusScreen_SetSummary.md), [SubtitlesTimeline_Play](SubtitlesTimeline_Play.md), [SystemBonusList_DrawRow](SystemBonusList_DrawRow.md), [TabBar_Select](TabBar_Select.md), [TabBar_SetTable](TabBar_SetTable.md), [TabRow_OnInput](TabRow_OnInput.md), [TavernRumours_FillRow](TavernRumours_FillRow.md), [TurnRow_Refresh](TurnRow_Refresh.md), [UIAddonFingerCursor_PlayDefault](UIAddonFingerCursor_PlayDefault.md), [UIAddonFingerCursor_PlayLoop](UIAddonFingerCursor_PlayLoop.md), [UIAddonFingerCursor_ResetPose](UIAddonFingerCursor_ResetPose.md), [UIAddonFingerCursor_SetPose](UIAddonFingerCursor_SetPose.md), [UIGadgetFFTOJobDetailWindow_SetJob](UIGadgetFFTOJobDetailWindow_SetJob.md), [UnitCard_ShowChangedParams](UnitCard_ShowChangedParams.md), [UnitDismissWindow_Show](UnitDismissWindow_Show.md), [UnitEquipPanel_Refresh](UnitEquipPanel_Refresh.md), [UnitInfoPanel_Fill](UnitInfoPanel_Fill.md), [UnitTags_ResetAll](UnitTags_ResetAll.md), [WorldMapBaseList_SelectTab](WorldMapBaseList_SelectTab.md), [WorldMapLocationPanel_Fill](WorldMapLocationPanel_Fill.md), [WorldMapNode_PlayTexChange](WorldMapNode_PlayTexChange.md), [WorldMapNode_SetLocationState](WorldMapNode_SetLocationState.md), [WorldMapRouteGrow_OnState](WorldMapRouteGrow_OnState.md), [WorldMapRoute_Refresh](WorldMapRoute_Refresh.md), [WorldMapRoute_SetGrey](WorldMapRoute_SetGrey.md), [ZodiacStoneBoard_Setup](ZodiacStoneBoard_Setup.md), [sub_140107914](sub_140107914.md), [sub_1401321FC](sub_1401321FC.md), [sub_14013DD70](sub_14013DD70.md), [sub_14013F71C](sub_14013F71C.md), [sub_14016FFC8](sub_14016FFC8.md), [sub_1402083B4](sub_1402083B4.md), [sub_1402A9C4C](sub_1402A9C4C.md), [sub_1402A9D5C](sub_1402A9D5C.md)

## Notes

State fields: struct GUINodeState.

## Open questions

None recorded.
