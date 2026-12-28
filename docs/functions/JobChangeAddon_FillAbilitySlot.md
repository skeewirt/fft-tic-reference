# JobChangeAddon_FillAbilitySlot

- **Address:** `0x14012F930`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char JobChangeAddon_FillAbilitySlot(UIAddonFFTOUnitJobChange2 *addon, const uint8_t *row, GUIComponent *slot)`
- **Callers:** JobPageList_AddRow (a row whose slot is shown), JobChangeAddon_OnListEvent (event 0x1E)
- **Callees:** AbilityViewSlot_SetKind, GUINode_FindPartByName, UICell_SetAbilityIcon, UICell_SetCommandIcon, GUINode_FindState, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one ability row of the Job Abilities view into its slot.

## Behavior

- V: the Ability state (AbilityViewSlot_SetKind 0), then the TextAbility and IconAbility parts from the row's +68: UICell_SetCommandIcon for a job command row (+72 set, and +178 clear), UICell_SetAbilityIcon otherwise (its flag 1 when +178 is set).
- V: the Grayout state when the row's +178 is set or its +160 is not negative, else Default.

## State touched

- Calls: [AbilityViewSlot_SetKind](AbilityViewSlot_SetKind.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [UICell_SetAbilityIcon](UICell_SetAbilityIcon.md), [UICell_SetCommandIcon](UICell_SetCommandIcon.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)

## Referenced by

- Called by: [JobChangeAddon_OnListEvent](JobChangeAddon_OnListEvent.md)

## Notes

Name is ours (was sub_14012F930).

## Open questions

What +68, +160 and +178 of the 180-byte row hold exactly.
