# StatusPanel_ShowSlotDetail

- **Address:** `0x140335300`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `void StatusPanel_ShowSlotDetail(uint8_t slot)`
- **Callers:** JobScreen_RefreshAfterChange, sub_1403358FC
- **Callees:** sub_140121938, sub_140115320, sub_140367980, JobRecord_FromJobId, sub_1400FBA58, sub_1402A286C, sub_140127960, StatusPreview_Build, JobCommandList_SetRecord, sub_1402A102C, UIListGadget_SetCount

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the right-hand detail of the Status screen's Equipment & Abilities slot under the cursor; for an ability slot it builds a command preview on its own stack and hands it to the job command window.

## Behavior

- V: slots 0..4 are the equipment slots, 5..9 the ability slots (5 the job command, 6 the secondary, 7..9 reaction, support, movement); the set word of an ability slot is read from the selected party unit.
- V: on the path that shows a command, a 0x634-byte preview on the function's own stack is cleared (sub_140127960), StatusPreview_Build fills it and JobCommandList_SetRecord hands it to the Status UI object ([[[qword_143CD9DA8] + 16] + 88] + 96).
- I: a preview that StatusPreview_FillAbilityRows writes past its 16 rows overwrites this function's stack (seen live as a fault).
- V: the slot its callers pass is the card's cursor row: JobScreen_RefreshAfterChange passes sub_1400ED3E8's answer, and the card's input step sub_1403358FC, in the card's state 1200 (CharaMenu_ApplyState), passes the row its cursor step reported.
- V (seen live 2026-12-14, a command written into the third ability entry of the card's request, the reaction row's): called with slot 7 it showed that entry as an ability, the one of the entry's number (6: Arise), although the entry's kind byte said command; with slot 6 and the same entry at the second command's place it showed the command (Items). So the slot number, not the entry, decides how a slot is shown.

## State touched

- Calls: [JobRecord_FromJobId](JobRecord_FromJobId.md), [StatusPreview_Build](StatusPreview_Build.md), [JobCommandList_SetRecord](JobCommandList_SetRecord.md), [UIListGadget_SetCount](UIListGadget_SetCount.md)

## Referenced by

- Observed behaviours: [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md)

## Notes

Name is ours (was sub_140335300).

## Open questions

? the equipment-slot branch (slots 0..4) was read only at its head; ? which ability slots take the passive branch (the unit word +62 decides between them).
