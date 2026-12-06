# JobPageList_AddRow

- **Address:** `0x140116140`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void JobPageList_AddRow(void *page, const void *row)`
- **Callers:** JobScreen_OpenJobPage, JobScreen_ShowJobAbilities
- **Callees:** UIListGadget_SetCount, UIRowArray180_Push, GUIComponentList_GetItemComponent, sub_14012F930

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds one 180-byte ability row to the job page's list: the list gadget's count grows by one and the row is appended to its row array.

## Behavior

- V: when the page object answers its virtual +16 and holds a list object at +120, it sets the gadget at list +7816 to its current item count (list +7840 -> +648) plus one, appends the row to the array at list +11680 (UIRowArray180_Push) and fills the new item component with the row.
- V: nothing in it bounds the number of rows: the array grows (JobScreen_OpenJobPage and JobScreen_ShowJobAbilities add one row per entry of their 146-row stack lists).
- V: when the new row's slot is shown at that moment JobChangeAddon_FillAbilitySlot draws it at once; other rows are drawn when they scroll into view (JobChangeAddon_OnListEvent, event 0x1E).

## State touched

- Calls: [UIListGadget_SetCount](UIListGadget_SetCount.md), [UIRowArray180_Push](UIRowArray180_Push.md), [GUIComponentList_GetItemComponent](GUIComponentList_GetItemComponent.md)

## Notes

Name is ours (was sub_140116140).

## Open questions

None recorded.
