# UnitEquipPanel_Refresh

- **Address:** `0x140295558`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitEquipPanel_Refresh(UnitEquipPanel *panel, UnitEquipRequest *req)`
- **Callers:** sub_1401247E0, sub_14012B694, sub_14019BFEC, sub_14019C10C, sub_14019C234, sub_14019C4A4, sub_140296EEC, sub_1402C19EC, sub_1402D6FB8, sub_140333FE0
- **Callees:** GUINode_StopState, GUINode_FindState, GUINode_PlayState, GUIComponent_StopAllStates, sub_1400D5A50, sub_1400FE9D0, sub_1401CD750, sub_14028F754, UnitPanel_FillJobLine, sub_14029BCD4, UnitEquipPanel_FillSlot, UITable_GetRowByKey, sub_1400FA7AC, EquipDetail_BuildCategoryLines, sub_14028F728, GUITextNode_SetTextById, UIGadgetFFTOVScrollText_Refit

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Refreshes a unit equipment panel from a request record: the combat set header, the job line, the five equipment rows and the equipment attribute text.

## Behavior

- V: does nothing when request byte +692 is 1 or the panel has no node (+32); otherwise the request is copied into the panel (+2196, 704 bytes).
- V: request byte +693 = 0xFF (no combat set; the code compares it with -1): 'HideEquipSet' plays on +32 and the node +48 plays 'ShowEquipSet%02d' for set byte +694 + 1, or 'Hide' when it is negative.
- V: byte +693 0..2 (a combat set): 'ShowEquipSet' and 'ShowEquipSet%02d' (set + 1) play, the set number goes into the text area at +1296, node +48 plays 'Hide'; 'ShowNone' / 'HideNone' follows request dword +136, and with +136 = 0 the refresh ends there.
- V: the job line through UnitPanel_FillJobLine(panel +24, panel +744, request +64, panel +2912); the panel's slot 7 with node +40 and request byte +164; the icon slot at +2040 from request +156 (sub_14029BCD4).
- V: panel byte +2901 = request byte +695 (a hand-layout flag); 'Equip2Hand' stops and 'Equip1Hand' plays whatever the flag; the rows 0 and 1 (+72, +128) are filled by UnitEquipPanel_FillSlot with item slots 0 and 1, swapped when the flag is set and the first item (request dword +172) is 0; the symbol node +120 gets the icon (+0x8) of UIEquipAbilitySlot row 10 when the flag is set, else row 0 (table 62); nodes +176 / +160 get byte +144 = flag clear.
- V: the hand-layout flag (request +695) stands for one weapon held in both hands: sub_1402C185C sets it from the unit record's grip word +64, a combat set's picture from the set's byte +463 (JobChange_FillUnitEntry).
- V: rows 2..9 (row object +72 + 56 x i) are filled by UnitEquipPanel_FillSlot: rows 2..4 with item slots 2..4 (kind 0), rows 5..9 with entries 0..4 and kind 1.
- V: the attribute text: a request record (first dword 3, then 4) collects the attributes of the five items at request +172 (16 bytes apart) through sub_1400FA7AC with the slot index 0..4; EquipDetail_BuildCategoryLines writes up to 1024 bytes with group filter +52 = -1; the text goes into the scroll text at +1440, or UI text 635 when it is empty; UIGadgetFFTOVScrollText_Refit(+1400) last.

## State touched

- Calls: [GUINode_StopState](GUINode_StopState.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUIComponent_StopAllStates](GUIComponent_StopAllStates.md), [UnitPanel_FillJobLine](UnitPanel_FillJobLine.md), [sub_14029BCD4](sub_14029BCD4.md), [UnitEquipPanel_FillSlot](UnitEquipPanel_FillSlot.md), [UITable_GetRowByKey](UITable_GetRowByKey.md), [sub_1400FA7AC](sub_1400FA7AC.md), [EquipDetail_BuildCategoryLines](EquipDetail_BuildCategoryLines.md), [GUITextNode_SetTextById](GUITextNode_SetTextById.md), [UIGadgetFFTOVScrollText_Refit](UIGadgetFFTOVScrollText_Refit.md)

## Referenced by

- Called by: [StatusScreen_SetEquipRequest](StatusScreen_SetEquipRequest.md), [sub_1402D6FB8](sub_1402D6FB8.md), [sub_140333FE0](sub_140333FE0.md)
- Observed behaviours: [DoublehandHidesTheOtherHand](../behaviors/DoublehandHidesTheOtherHand.md)

## Notes

Table 62 is UIEquipAbilitySlot (see the behaviour UIEquipAbilitySlotFeedsIconAndSubTabs).

## Open questions

? the meaning of request dword +136 beyond 'ShowNone' / 'HideNone'; ? what the panel's slot 7 draws.
