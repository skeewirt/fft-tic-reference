# JobCommandList_SetRecord

- **Address:** `0x140128990`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `void *JobCommandList_SetRecord(JobCommandListUi *ui, StatusPreview *rec)`
- **Callers:** StatusPanel_ShowSlotDetail, sub_14033564C
- **Callees:** sub_1402A286C, sub_1402A1308, sub_14002620C, sub_1400FE9D0, sub_1401CC324, UIListGadget_SetCount

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Hands a command preview to the Status screen's job command window (View Abilities): keeps a copy, fills the detail panel and the window's list of ability rows, and sets the list gadget's count.

## Behavior

- V: copies the whole 0x634-byte preview into ui + 8520 and shows the detail state when the command row's id (rec + 1472) is above 0.
- V: with an id above 0: the detail panel is filled from the preview (sub_1402A1308 on ui + 808), and two text entries are made from the command row (rec + 1408) and the job record (rec + 1488).
- V: the window's row list is a growable array at ui + 0x2128 (begin +8, end +0x10, capacity +0x18): it is emptied (end = begin), then each of the preview's rows 0 .. count - 1 (count = the signed byte rec + 0x62C) is appended as 88 bytes, through sub_1401CC324 when end has reached the capacity.
- V: last, UIListGadget_SetCount(ui + 8096, count): the gadget draws 16 cells (2 columns of 8) over the list.
- V (seen live 2026-12-03): with more than 16 rows in the array and that count given, the gadget shows a scroll bar and scrolls its 16 cells over every row (23 checked), the detail panel following the cursor.

## State touched

- Calls: [sub_14002620C](sub_14002620C.md), [UIListGadget_SetCount](UIListGadget_SetCount.md)

## Referenced by

- Called by: [EquipAbilityList_ShowEntryDetail](EquipAbilityList_ShowEntryDetail.md), [StatusPanel_ShowSlotDetail](StatusPanel_ShowSlotDetail.md)

## Notes

Name is ours (was sub_140128990). The gadget is bound to the layout's JobCommandListWindow ('ListJobCommand') by sub_140127CEC.

## Open questions

None recorded.
