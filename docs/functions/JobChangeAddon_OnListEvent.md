# JobChangeAddon_OnListEvent

- **Address:** `0x14012DFA8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char JobChangeAddon_OnListEvent(UIAddonFFTOUnitJobChange2 *addon, GUIComponentList *list, int *event)`
- **Callers:** the UIAddonFFTOUnitJobChange2 vtable (0x1407117F8)
- **Callees:** GUIComponentList_GetItemComponent, AbilityViewSlot_SetKind, JobChangeAddon_FillAbilitySlot, sub_1401328D0, sub_1402A286C, sub_1402A1308, sub_1400FBA58, sub_1402A102C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The job screen addon's list events (a virtual of UIAddonFFTOUnitJobChange2): slot binding, hover and focus of the job page list and of the Job Abilities view.

## Behavior

- V: event 0x1E (a slot now shows item event[1]): for the Job Abilities view (the slot component's +544 = 13) the row is view row + 180 x the slot's item (+648); a row whose dword +64 (the ability id) or byte +72 (the job command row) is set gets the Ability state and JobChangeAddon_FillAbilitySlot, any other row the Category state at an even index and Blank at an odd one (AbilityViewSlot_SetKind, no label); for the job page list (other kinds) sub_1401328D0 with the job page row (+11656).
- V: event 0x20 (the cursor's item): on the view, the detail panel: a job command row is copied whole into the panel (sub_1402A1308); an ability row (+64 > 0) fills it from the id and byte +178 (sub_1400FBA58, sub_1402A102C) with the current job's record; on another list sub_14013297C.
- V: event 0x1C sets +19036 when the slot is a job page slot; event 4 moves +19036 into +19035; event 0xC on a list of kind 17 goes to the event-0x20 tail.

## State touched

- Calls: [GUIComponentList_GetItemComponent](GUIComponentList_GetItemComponent.md), [AbilityViewSlot_SetKind](AbilityViewSlot_SetKind.md), [JobChangeAddon_FillAbilitySlot](JobChangeAddon_FillAbilitySlot.md)

## Notes

Name is ours (was sub_14012DFA8). The other event numbers are not read.

## Open questions

None recorded.
