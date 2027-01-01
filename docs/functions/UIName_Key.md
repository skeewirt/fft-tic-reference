# UIName_Key

- **Address:** `0x1403D87BC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `NameKey *UIName_Key(NameKey *out, const char *name)`
- **Callers:** JobTree_*, UI setters
- **Callees:** sub_1403D8A24

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds a lookup key for a node/state name: out->str = name, out->id = interned id (via the global name table qword_143CDA2A0).

## Behavior

- V: out+8 = 0, out+0 = Str1, then sub_1403D8A24(table, out, name, 0) interns the string. Callers release the key with sub_1403D8D1C when out+8 != 0.

## State touched

- Reads: [g_UINameTable](../globals/g_UINameTable.md)

## Referenced by

- Called by: [AbilityCard_ShowCommand](AbilityCard_ShowCommand.md), [AbilityViewSlot_SetKind](AbilityViewSlot_SetKind.md), [AfterBattle_ShowBraveFaithWarnings](AfterBattle_ShowBraveFaithWarnings.md), [AfterBattle_ShowLeavingUnits](AfterBattle_ShowLeavingUnits.md), [BUi_CommandAddonBind](BUi_CommandAddonBind.md), [BUi_CommandAddonFillActionMenu](BUi_CommandAddonFillActionMenu.md), [BUi_CommandAddonSelectRadio](BUi_CommandAddonSelectRadio.md), [BUi_CommandAddonSetListTitle](BUi_CommandAddonSetListTitle.md), [BarTop_Setup](BarTop_Setup.md), [BattleDialog_Place](BattleDialog_Place.md), [BattleJoinAddon_Show](BattleJoinAddon_Show.md), [BattleMain_UpdateFrame](BattleMain_UpdateFrame.md), [BattleMsg_UnitTurnScene](BattleMsg_UnitTurnScene.md), [Battle_InitScene](Battle_InitScene.md), [Battle_MenuMoveCursor](Battle_MenuMoveCursor.md), [BgmMode_DrawRow](BgmMode_DrawRow.md), [BookShelf_RefreshBookmarks](BookShelf_RefreshBookmarks.md), [ChronicleCharaList_PlayNodeState](ChronicleCharaList_PlayNodeState.md), [ChronicleCharaList_ResetNodeStates](ChronicleCharaList_ResetNodeStates.md), [ChronicleCharaList_ZoomChart](ChronicleCharaList_ZoomChart.md), [ClassicSubtitles_SetState](ClassicSubtitles_SetState.md), [ConfirmWindow_BindByName](ConfirmWindow_BindByName.md), [EventEndSlate_ShowTask](EventEndSlate_ShowTask.md), [EventNode_PlayShow](EventNode_PlayShow.md), [EventSubquestPanel_Run](EventSubquestPanel_Run.md), [EventWindow_BindNodes](EventWindow_BindNodes.md), [EventWindow_LayoutBalloon](EventWindow_LayoutBalloon.md), [FaceWidget_SetFace](FaceWidget_SetFace.md), [GUIComponentList_MeasureCells](GUIComponentList_MeasureCells.md), [GUIList_SetCount](GUIList_SetCount.md), [GUINode_BuildFromFile](GUINode_BuildFromFile.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md), [GUINode_SetCursorOverState](GUINode_SetCursorOverState.md), [GUITabButton_Deselect](GUITabButton_Deselect.md), [GUITabButton_Select](GUITabButton_Select.md), [GUIWidget_EnsureSlotGroup](GUIWidget_EnsureSlotGroup.md), [GuiImage_SetIconById](GuiImage_SetIconById.md), [GuideBar_LayoutRow](GuideBar_LayoutRow.md), [GuideEntry_Fill](GuideEntry_Fill.md), [GuideSlot_DrawButtons](GuideSlot_DrawButtons.md), [JobChange_RunPreviewAnim](JobChange_RunPreviewAnim.md), [JobTreePanel_SetTextKey](JobTreePanel_SetTextKey.md), [JobTree_RefreshAddon](JobTree_RefreshAddon.md), [JobTree_SetArrowState](JobTree_SetArrowState.md), [JobTree_SetLabelState](JobTree_SetLabelState.md), [Launcher_DrawControlsPage](Launcher_DrawControlsPage.md), [Launcher_DrawInfoPage](Launcher_DrawInfoPage.md), [Launcher_DrawStartPage](Launcher_DrawStartPage.md), [ListRow_SetGrayout](ListRow_SetGrayout.md), [MainTab_BindNodes](MainTab_BindNodes.md), [MainTab_SelectTab](MainTab_SelectTab.md), [MenuButtonLeft_BindNodes](MenuButtonLeft_BindNodes.md), [MenuButtonLeft_SetButtonEnabled](MenuButtonLeft_SetButtonEnabled.md), [OpeningCredit_End](OpeningCredit_End.md), [PlaceCaption_Bind](PlaceCaption_Bind.md), [PlaceCaption_Play](PlaceCaption_Play.md), [PlaceCaption_SetOneLine](PlaceCaption_SetOneLine.md), [RumourList_OnInput](RumourList_OnInput.md), [SaveLoadList_Refresh](SaveLoadList_Refresh.md), [ScrollHelper_Bind](ScrollHelper_Bind.md), [ShopItemList_FillRow](ShopItemList_FillRow.md), [SortieScreen_BindBoxes](SortieScreen_BindBoxes.md), [SortieScreen_SetArea0Face](SortieScreen_SetArea0Face.md), [SortieScreen_SetArea1Face](SortieScreen_SetArea1Face.md), [SortieScreen_ShowAreaBoxes](SortieScreen_ShowAreaBoxes.md), [StatusScreen_DrawLists](StatusScreen_DrawLists.md), [StatusScreen_SetEntry](StatusScreen_SetEntry.md), [StatusScreen_SetSummary](StatusScreen_SetSummary.md), [SubtitlesTimeline_Play](SubtitlesTimeline_Play.md), [TabBar_ClearClick](TabBar_ClearClick.md), [TabBar_Select](TabBar_Select.md), [TabBar_SetTable](TabBar_SetTable.md), [TabRow_BindNodes](TabRow_BindNodes.md), [TavernRumours_FillRow](TavernRumours_FillRow.md), [TitlePlaymode_ShowBirthSign](TitlePlaymode_ShowBirthSign.md), [UIAddonFFTOEvent_vfunc_2](UIAddonFFTOEvent_vfunc_2.md), [UIAddonRamzaJobChange_BindNodes](UIAddonRamzaJobChange_BindNodes.md), [UIGadgetFFTOJobDetailWindow_SetJob](UIGadgetFFTOJobDetailWindow_SetJob.md), [UIModal_FindActiveRow](UIModal_FindActiveRow.md), [UIName_KeyIndexed](UIName_KeyIndexed.md), [UIRadioButtonMenu_BindByNames](UIRadioButtonMenu_BindByNames.md), [UnitTag_BindParts](UnitTag_BindParts.md), [WorldMapBaseList_SelectTab](WorldMapBaseList_SelectTab.md), [WorldMapScreen_BindNodes](WorldMapScreen_BindNodes.md), [WorldMapScreen_IsLocationChanging](WorldMapScreen_IsLocationChanging.md), [WorldMapTop_SetPartyMarker](WorldMapTop_SetPartyMarker.md), [WorldSituationBalloon_Layout](WorldSituationBalloon_Layout.md), [sub_1400F7378](sub_1400F7378.md), [sub_140107914](sub_140107914.md), [sub_1401319FC](sub_1401319FC.md), [sub_14013DD70](sub_14013DD70.md), [sub_140141694](sub_140141694.md), [sub_140141F34](sub_140141F34.md), [sub_1402083B4](sub_1402083B4.md), [sub_14029BCD4](sub_14029BCD4.md), [sub_1402A9C4C](sub_1402A9C4C.md), [sub_1402A9D5C](sub_1402A9D5C.md), [sub_1403DABF0](sub_1403DABF0.md)

## Notes

Every by-name lookup in the tree code is UIName_Key followed by a Find.

## Open questions

None recorded.
