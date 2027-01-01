# UIName_ReleaseKey

- **Address:** `0x1403D8D1C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int64_t UIName_ReleaseKey(NameTable *table, uint32_t keyId)`
- **Callers:** 958 callers (UIName_Key users everywhere)
- **Callees:** sub_140011804 (free), memset, sub_1403EF12C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Drops one reference to an interned UI name; frees the string and shrinks the bucket when the count reaches zero.

## Behavior

- V: `keyId` packs the slot as `bucket | index << 16`; 0 means no key and returns 0 without touching anything.
- V: the bucket is at table + 32*bucket (vector of 16-byte slots); an out-of-range index returns 0.
- V: decrements the 16-bit refcount at slot+12; at zero or below it frees the string (slot+0) when the owned byte (+14) is set, clears the slot and trims trailing empty slots of the bucket.
- V: 958 callers (every code path that built a key with UIName_Key); the standard call is `UIName_ReleaseKey(g_UINameTable, key.id)` with the id taken from the key object (+8).

## Referenced by

- Called by: [AbilityCard_ShowCommand](AbilityCard_ShowCommand.md), [AfterBattle_ShowBraveFaithWarnings](AfterBattle_ShowBraveFaithWarnings.md), [AfterBattle_ShowLeavingUnits](AfterBattle_ShowLeavingUnits.md), [BUi_CommandAddonBind](BUi_CommandAddonBind.md), [BUi_CommandAddonFillActionMenu](BUi_CommandAddonFillActionMenu.md), [BUi_CommandAddonSelectRadio](BUi_CommandAddonSelectRadio.md), [BarTop_Setup](BarTop_Setup.md), [BattleDialog_Place](BattleDialog_Place.md), [BattleJoinAddon_Show](BattleJoinAddon_Show.md), [BattleMain_UpdateFrame](BattleMain_UpdateFrame.md), [Battle_InitScene](Battle_InitScene.md), [Battle_MenuMoveCursor](Battle_MenuMoveCursor.md), [ClassicSubtitles_SetState](ClassicSubtitles_SetState.md), [EventWindow_BindNodes](EventWindow_BindNodes.md), [FaceWidget_SetFace](FaceWidget_SetFace.md), [GUIComponentList_MeasureCells](GUIComponentList_MeasureCells.md), [GUIFontSlotGroup_Destroy](GUIFontSlotGroup_Destroy.md), [GUIList_SetCount](GUIList_SetCount.md), [GUITabButton_Deselect](GUITabButton_Deselect.md), [GUITabButton_Select](GUITabButton_Select.md), [GuideEntry_Fill](GuideEntry_Fill.md), [GuideSlot_DrawButtons](GuideSlot_DrawButtons.md), [JobChange_RunPreviewAnim](JobChange_RunPreviewAnim.md), [Launcher_DrawControlsPage](Launcher_DrawControlsPage.md), [Launcher_DrawStartPage](Launcher_DrawStartPage.md), [ListRow_SetGrayout](ListRow_SetGrayout.md), [OpeningCredit_End](OpeningCredit_End.md), [PlaceCaption_Bind](PlaceCaption_Bind.md), [PlaceCaption_Play](PlaceCaption_Play.md), [PlaceCaption_SetOneLine](PlaceCaption_SetOneLine.md), [RumourList_OnInput](RumourList_OnInput.md), [SaveLoadList_Refresh](SaveLoadList_Refresh.md), [ScrollHelper_Bind](ScrollHelper_Bind.md), [StatusScreen_DrawLists](StatusScreen_DrawLists.md), [StatusScreen_SetEntry](StatusScreen_SetEntry.md), [StatusScreen_SetSummary](StatusScreen_SetSummary.md), [SubtitlesTimeline_Play](SubtitlesTimeline_Play.md), [TavernRumours_FillRow](TavernRumours_FillRow.md), [TitlePlaymode_ShowBirthSign](TitlePlaymode_ShowBirthSign.md), [UIAddonRamzaJobChange_BindNodes](UIAddonRamzaJobChange_BindNodes.md), [UIModal_FindActiveRow](UIModal_FindActiveRow.md), [UIRadioButtonMenu_BindByNames](UIRadioButtonMenu_BindByNames.md), [UiNames_InstallCoreNames](UiNames_InstallCoreNames.md), [UnitTag_BindParts](UnitTag_BindParts.md), [WorldMapBaseList_SelectTab](WorldMapBaseList_SelectTab.md), [WorldMapScreen_IsLocationChanging](WorldMapScreen_IsLocationChanging.md), [WorldMapTop_SetPartyMarker](WorldMapTop_SetPartyMarker.md), [WorldSituationBalloon_Layout](WorldSituationBalloon_Layout.md), [sub_140141694](sub_140141694.md), [sub_140141F34](sub_140141F34.md)
- Observed behaviours: [AnInterfaceNameCountsItsHoldersInSixteenBits](../behaviors/AnInterfaceNameCountsItsHoldersInSixteenBits.md)

## Notes

Pairs with UIName_Intern.

## Open questions

None recorded.
