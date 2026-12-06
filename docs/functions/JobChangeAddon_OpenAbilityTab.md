# JobChangeAddon_OpenAbilityTab

- **Address:** `0x14012F138`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void JobChangeAddon_OpenAbilityTab(UIAddonFFTOUnitJobChange2 *addon, int count, int tab, unsigned int command)`
- **Callers:** JobScreen_ShowJobAbilities (tab 0 with the job command, then tabs 1..4 with each tab's count)
- **Callees:** UIListGadget_SetCount, UIRowArray180_Push, GUIComponentList_GetItemComponent, AbilityViewSlot_SetKind, GUINode_FindPartByName, UITable_GetRowByKey, JobTable_GetRow, JobCommandTable_GetRow, ConfirmWindow_SetArgs

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens one section of the Job Abilities view: tab 0 (the job command) restarts the view; a section with rows gets its header row.

## Behavior

- V: tab 0 sets the gadget's count to 0, empties the view rows (+11688 / +11696), sets the list node's height to 1080, and builds the confirm window's arguments (ConfirmWindow_SetArgs) from the selected job record's text (+8832 + 148 x index) and the job command's name (command = -1: the job's own command, the dword +32 of its JobTable row).
- V: with count > 0: when the view holds an odd number of rows it first pushes a blank row (a 180-byte zero row, UIRowArray180_Push; Blank state on its slot), then a header pair: two zero rows at the next even index; the header's slot (only if shown at that moment) gets the Category state, its TextCategory part the tab's text id (dword_140711760[tab]: 0x26C..0x270 for tabs 0..4) and its Image02 part the icon of UITable 0x3E row max(tab - 1, 0) + 6; the slot beside it the Blank state.
- V: a header whose slot is not shown at that moment gets no label here, and JobChangeAddon_OnListEvent only sets its state when it scrolls into view: its recycled slot keeps the label it showed last (seen live: 'Job Command' on the Reaction, Support and Movement headers of a long view).
- V: tab 4 with a list node at +96: the node's state 'Num%02d' with (rows + count + 1) / 2 clamped to 8..18 (the view's height), then the component's allocated size and the list's layout.

## State touched

- Calls: [UIListGadget_SetCount](UIListGadget_SetCount.md), [UIRowArray180_Push](UIRowArray180_Push.md), [GUIComponentList_GetItemComponent](GUIComponentList_GetItemComponent.md), [AbilityViewSlot_SetKind](AbilityViewSlot_SetKind.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [UITable_GetRowByKey](UITable_GetRowByKey.md), [JobTable_GetRow](JobTable_GetRow.md), [JobCommandTable_GetRow](JobCommandTable_GetRow.md), [ConfirmWindow_SetArgs](ConfirmWindow_SetArgs.md)

## Notes

Name is ours (was sub_14012F138). The abilities of a tab are added after it by JobPageList_AddRow.

## Open questions

None recorded.
