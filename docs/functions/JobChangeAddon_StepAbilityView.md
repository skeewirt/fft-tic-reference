# JobChangeAddon_StepAbilityView

- **Address:** `0x140131538`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void JobChangeAddon_StepAbilityView(UIAddonFFTOUnitJobChange2 *addon, void *input, int *event, int a4, int a5, int a6)`
- **Callers:** sub_14012E82C (the addon's input)
- **Callees:** sub_1402A2964, ListIndex_StepByInput, GUIComponentList_GetItemComponent, UIListGadget_SetCursor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The cursor step of the Job Abilities view (the job command row and each tab's abilities, two to a line): it moves the cursor in the pressed direction and skips the rows that are not abilities.

## Behavior

- V: the addon's input window (+3104) handles the event first (its vtable +64, with the event and the input); when the event is then 105 it is rewritten to 1400 for a6 = 1401 and to 1404 for a6 = 1405, and nothing moves.
- V: otherwise, unless sub_1402A2964(addon + 176) reports the confirm window busy, it steps from the cursor (the view's list gadget at +0x1E88, cursor at +0x1EE8): ListIndex_StepByInput(from, 2, count - 1, columns, a4, a5, 0) with the GUIComponentList's count (+648) and columns (+652); a step that returns the same index ends the move.
- V: the target's slot is read with GUIComponentList_GetItemComponent: a slot of kind 10 whose selectable byte +0x23B is set gets the cursor (UIListGadget_SetCursor(gadget, target, target, 0), when it differs from the starting cursor); a slot with the byte clear (a header or a blank) is stepped over from there; at most 10 steps.
- V: a target outside the shown window has no slot (GetItemComponent returns 0): that step neither moves the cursor nor advances, so the remaining tries repeat it and the cursor stays.
- V (seen live, a tab of 172 abilities): the cursor stopped on the last line above a header that lay below the shown window and never reached the next tab; a tab of 28 abilities stopped the same way above its next header. A view that fits its window has a slot for every row.

## State touched

- Calls: [ListIndex_StepByInput](ListIndex_StepByInput.md), [GUIComponentList_GetItemComponent](GUIComponentList_GetItemComponent.md), [UIListGadget_SetCursor](UIListGadget_SetCursor.md)

## Notes

Name is ours (was sub_140131538). The row behind a slot is in the addon's view rows (+11688); JobChangeAddon_OnListEvent's rule decides a slot's kind from it.

## Open questions

What the events 1400 / 1404 and a6 1401 / 1405 stand for.
