# UnitCard_ShowChangedParams

- **Address:** `0x14011C940`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int64_t UnitCard_ShowChangedParams(void *list, void *node, UnitCardRecord *card)`
- **Callers:** sub_1401199CC, RosterList_StoreCell, sub_14011BA58
- **Callees:** GUINode_FindState, GUINode_PlayState, GUINode_StopState, GUINode_FindPartByName, GUITextNode_SetTextById, UITable_GetRowByKeys

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one place of a list of units (the roster and the lists like it) from its record: how the unit stands there, and the parameters that change.

## Behavior

- V: by the record's +0xB5: 4 plays ShowUnavailable and Unit and writes the text whose number is at list + 5048 with the days (+0xB6, signed: 0xFF reads -1) into Text00; 2 plays HideUnavailable and Egg; the others HideUnavailable and Unit, 1 with ShowEmpty on the Unit node.
- V: lines 734..847: per changed parameter the 'TextBoardParameter%02d' board: 'Red' or 'Blue' by the sign of the change, 'Title' = the UIEquipDetailNumParam row's text +0x8 with the value, 'Icon' +248 = the UIUnitStatusNumParam row's icon_part (+0x4), 'ShowPercent' or 'HidePercent' by that row's percent byte (+0xC).

## State touched

- Calls: [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUITextNode_SetTextById](GUITextNode_SetTextById.md), [UITable_GetRowByKeys](UITable_GetRowByKeys.md)

## Referenced by

- Observed behaviours: [EquipDetailParameterLists](../behaviors/EquipDetailParameterLists.md)

## Notes

The name is ours and tells only the second half.

## Open questions

None recorded.
