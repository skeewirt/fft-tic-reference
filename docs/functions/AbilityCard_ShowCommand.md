# AbilityCard_ShowCommand

- **Address:** `0x1402A1308`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char AbilityCard_ShowCommand(void *card, void *record)`
- **Callers:** BattleMenuWindows_ShowCommandCard, JobChangeAddon_OnListEvent, JobCommandList_SetRecord, sub_140129B60
- **Callees:** AbilityHelp_SetCostSpeedElement, GUINode_PlayStateAtFrame, GUINode_SetSize, GUINode_StopState, GUITextNode_UpdateLayout, JobTreePanel_FillTexts, UIName_Key, UIName_ReleaseKey, sub_1400F5828, UICell_SetCommandIcon, sub_14029F3F8, sub_1402A20A4, sub_1402A26B4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the same card for a job command instead of an ability.

## Behavior

- V: from the record: command id +1472, icon +1476, +1480, texts from +1488. The card keeps the id at +656; it has one page and neither cost nor speed (both are given as -1).
- V: the background (+168) is given the text's height, at least 525, and the page marks (+48) are hidden.

## State touched

- Calls: [AbilityHelp_SetCostSpeedElement](AbilityHelp_SetCostSpeedElement.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUINode_SetSize](GUINode_SetSize.md), [GUINode_StopState](GUINode_StopState.md), [GUITextNode_UpdateLayout](GUITextNode_UpdateLayout.md), [JobTreePanel_FillTexts](JobTreePanel_FillTexts.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [UICell_SetCommandIcon](UICell_SetCommandIcon.md), [sub_1402A20A4](sub_1402A20A4.md)

## Open questions

None recorded.
