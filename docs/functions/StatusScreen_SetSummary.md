# StatusScreen_SetSummary

- **Address:** `0x140124224`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void StatusScreen_SetSummary(void *screen, void *summary)`
- **Callers:** sub_140114ECC
- **Callees:** GUICore_FocusNode, GUINode_FindState, GUINode_PlayState, GUINode_PlayStateAtFrame, GUINode_StopState, GUISwitch_SetOff, GUITextNode_SetTextById, UIName_Key, UIName_ReleaseKey, sub_1400F5828, sub_1400F6068, sub_140124D54, sub_140124DC4, sub_140125414, EquipDetailParam_SetNode, sub_1401265DC, MenuButtonLeft_SetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies the 100-byte unit summary into the status screen and refreshes the tabs.

## Behavior

- V: copies the 100-byte unit summary (the output of sub_1402C1628) to screen +7264..+7363, then refreshes the tabs by the unit kind byte +7264 and the mode +7348.

## State touched

- Calls: [GUICore_FocusNode](GUICore_FocusNode.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUINode_StopState](GUINode_StopState.md), [GUISwitch_SetOff](GUISwitch_SetOff.md), [GUITextNode_SetTextById](GUITextNode_SetTextById.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [EquipDetailParam_SetNode](EquipDetailParam_SetNode.md), [MenuButtonLeft_SetRow](MenuButtonLeft_SetRow.md)

## Notes

Head read only: the tab refresh was not followed in detail. Record: UnitSummaryRecord.

## Open questions

? the tab refresh steps.
