# AbilityViewSlot_SetKind

- **Address:** `0x140132C58`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AbilityViewSlot_SetKind(void *unused, GUIComponent *slot, int kind)`
- **Callers:** JobChangeAddon_OnListEvent, JobChangeAddon_OpenAbilityTab, JobChangeAddon_FillAbilitySlot
- **Callees:** GUIComponent_StopAllStates, UIName_Key, GUINode_FindState, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a slot of the Job Abilities view its kind: 0 Ability, 1 Category (a header), 2 Blank.

## Behavior

- V: with a slot: all its states stopped, the state named 'Ability', 'Category' or 'Blank' played; its selectable byte +571 (+0x23B) = (kind == 0). A null slot does nothing.

## State touched

- Calls: [GUIComponent_StopAllStates](GUIComponent_StopAllStates.md), [UIName_Key](UIName_Key.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)

## Referenced by

- Called by: [JobChangeAddon_FillAbilitySlot](JobChangeAddon_FillAbilitySlot.md), [JobChangeAddon_OnListEvent](JobChangeAddon_OnListEvent.md), [JobChangeAddon_OpenAbilityTab](JobChangeAddon_OpenAbilityTab.md)

## Notes

Name is ours (was sub_140132C58). The first argument is not read.

## Open questions

None recorded.
