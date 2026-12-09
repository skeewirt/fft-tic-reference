# UIRadioButtonMenu_BindByNames

- **Address:** `0x1402AD68C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIRadioButtonMenu_BindByNames(void *menu, GUINode *parent, const char **names, size_t count)`
- **Callers:** BUi_CommandAddonBind, sub_1401021CC, sub_14010F988, sub_140110108, sub_1401352C4, sub_140140C58, sub_1401432C8
- **Callees:** UIName_Key, GUINode_FindDescendant, UIName_ReleaseKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds the descendants of a node with the given names to a radio button menu, in order, and registers the menu's id as one of each node's owners.

## Behavior

- V: for each name finds the descendant (GUINode_FindDescendant), stops at the first missing one, puts the menu's id (+8) in the first free owner slot of the node (+584, four slots) and appends the node to the menu (count at +16, nodes from +24).
- V: the command addon binds ActionMenu's rows with it (four names, a count of 4) into its menu at +1144 (BUi_CommandAddonBind).

## State touched

- Calls: [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [UIName_ReleaseKey](UIName_ReleaseKey.md)

## Referenced by

- Called by: [BUi_CommandAddonBind](BUi_CommandAddonBind.md)

## Notes

Was sub_1402AD68C. The same loop as UIRadioButtonMenu_AddItem for a list of names.

## Open questions

? how many nodes a menu holds (its twin at the command addon +840 leaves 32 slots before the next field).
