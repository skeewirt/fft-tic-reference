# Input_TestAction

- **Address:** `0x1400FC598`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `char sub_1400FC598(int mask, int selector, unsigned actionId, char mode)`
- **Callers:** about 90 event/message/battle routines, e.g. `EventMessage_Task`, `EventScript_Run`, `ScenePad_UpdateRepeat`
- **Callees:** `sub_1400FC4E0`, `sub_1400F6C8C`, `sub_1400F0D00`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The event system's "is this action down" test against the current merged button mask.

## Behavior

- V: returns 0 immediately while the PauseManager's current pause row says input is locked: the byte at offset 0x17 of the pause manager (`qword_143CD9E60`) gives the stack depth, which indexes the id stack starting at offset 0x14, and a control value of 2 means paused.
- V: mode 1: returns `(mask & sub_1400FC4E0(selector)) != 0`.
- V: selector 0: returns `sub_1400F0D00(qword_143CD9EE8 + 8, actionId)` (a pure table query, no current state).
- V: otherwise, when `mask != 0` and `mask & Input_ActionBit(actionId)` is non-zero, returns 1: a set bit of the press word answers before the rows are looked at.
- V (2026-12-27): else (also when `mask != 0` and its bit is clear) tests two bytes at `qword_143CD9EE8 + 0x56A + 48*actionId` (16 bytes apart) and returns 1 if either is non-zero.

## Referenced by

- Called by: [AfterBattle_ShowBraveFaithWarnings](AfterBattle_ShowBraveFaithWarnings.md), [BattleCommand_BuildScreen](BattleCommand_BuildScreen.md), [BattleTarget_PickTileStep](BattleTarget_PickTileStep.md), [BattleUnitEditor_Run](BattleUnitEditor_Run.md), [Battle_InitScene](Battle_InitScene.md), [Battle_StateConfirmAction](Battle_StateConfirmAction.md), [Boot_Frame](Boot_Frame.md), [Boot_MovieFrame](Boot_MovieFrame.md), [ClassicItemUi_OpScrollList](ClassicItemUi_OpScrollList.md), [ClassicItemUsePage_Run](ClassicItemUsePage_Run.md), [ClassicJobDetailPage_Run](ClassicJobDetailPage_Run.md), [ClassicUi_OpScrollList](ClassicUi_OpScrollList.md), [Deployment_HandleInput](Deployment_HandleInput.md), [Errand_BoardConfirmInput](Errand_BoardConfirmInput.md), [Errand_ConfirmDialogInput](Errand_ConfirmDialogInput.md), [Errand_PickInput](Errand_PickInput.md), [Errand_RunningConfirmInput](Errand_RunningConfirmInput.md), [Errand_RunningListInput](Errand_RunningListInput.md), [Errand_StartConfirmInput](Errand_StartConfirmInput.md), [EventControl_PausedTick](EventControl_PausedTick.md), [EventControl_RunningTick](EventControl_RunningTick.md), [EventControl_TryOpenPause](EventControl_TryOpenPause.md), [EventMessage_Task](EventMessage_Task.md), [EventScript_SkipTick](EventScript_SkipTick.md), [EventVarEditor_ListInput](EventVarEditor_ListInput.md), [EventViewer_EntryPage](EventViewer_EntryPage.md), [EventWindow_ChoiceInput](EventWindow_ChoiceInput.md), [JobPage_ListInput](JobPage_ListInput.md), [JobScreen_BuildLearnList](JobScreen_BuildLearnList.md), [JobScreen_FillUnitRows](JobScreen_FillUnitRows.md), [JobScreen_RefreshLearnList](JobScreen_RefreshLearnList.md), [JobTree_HandleInput](JobTree_HandleInput.md), [LegacyMenu_ConfirmRow](LegacyMenu_ConfirmRow.md), [LegacyMenu_NumberEntryTask](LegacyMenu_NumberEntryTask.md), [LegacyOptions_DrawTask](LegacyOptions_DrawTask.md), [ListIndex_StepByInput](ListIndex_StepByInput.md), [MenuCtl_Entry24](MenuCtl_Entry24.md), [MenuCtl_Entry26](MenuCtl_Entry26.md), [MenuCtl_Entry33](MenuCtl_Entry33.md), [MenuCtl_Entry43](MenuCtl_Entry43.md), [MenuCtl_Entry52](MenuCtl_Entry52.md), [MenuWindow_TestConfirm](MenuWindow_TestConfirm.md), [MovieControl_PausedTick](MovieControl_PausedTick.md), [MovieControl_TryOpenPause](MovieControl_TryOpenPause.md), [OpeningMenu_Task](OpeningMenu_Task.md), [OpeningMessage_Step](OpeningMessage_Step.md), [OpeningSubmenu_Task](OpeningSubmenu_Task.md), [OpeningTask_12](OpeningTask_12.md), [OpeningTask_5](OpeningTask_5.md), [OpeningTask_6](OpeningTask_6.md), [OpeningTask_7](OpeningTask_7.md), [PagedText_Step](PagedText_Step.md), [StatusGlossary_Input](StatusGlossary_Input.md), [StatusScreen_EquipInput](StatusScreen_EquipInput.md), [StatusScreen_HandleInput](StatusScreen_HandleInput.md), [TavernTop_OnInput](TavernTop_OnInput.md), [Tavern_TopInput](Tavern_TopInput.md), [UIAddonFFTOEvent_vfunc_2](UIAddonFFTOEvent_vfunc_2.md), [UIListGadget_ClassicInput](UIListGadget_ClassicInput.md), [UiPage_ChoicePromptInput](UiPage_ChoicePromptInput.md), [UiScript_OpScrollList](UiScript_OpScrollList.md), [WorldMap_ScreenInput](WorldMap_ScreenInput.md), [sub_14020A7F0](sub_14020A7F0.md), [sub_14021C620](sub_14021C620.md), [sub_1402C80D8](sub_1402C80D8.md), [sub_1402D58EC](sub_1402D58EC.md), [sub_1402D5FE4](sub_1402D5FE4.md), [sub_1403015A4](sub_1403015A4.md), [sub_140333974](sub_140333974.md), [sub_1403358FC](sub_1403358FC.md), [sub_1403456D4](sub_1403456D4.md), [sub_140366ABC](sub_140366ABC.md), [sub_140366FE0](sub_140366FE0.md), [sub_140372F9C](sub_140372F9C.md), [sub_140373DE8](sub_140373DE8.md), [sub_14039297C](sub_14039297C.md)
- Observed behaviours: [JobTreePanelLookups](../behaviors/JobTreePanelLookups.md)

## Notes

`mask` is the dword pointed to by `off_1407DCB48` (0x140D407E0) or `off_1407DD348` (0x140D407E4). `sub_1400F6C8C` maps an action id to a 16-bit button bit through the runtime binding table; with identity defaults Ctrl (17) is 0x04 and Shift (16) is 0x20 (I).

## Open questions

? the exact default binding rows; ? who writes 0x140D407E0/E4.
