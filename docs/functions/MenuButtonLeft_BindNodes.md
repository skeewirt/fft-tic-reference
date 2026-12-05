# MenuButtonLeft_BindNodes

- **Address:** `0x1402AB7E8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MenuButtonLeft_BindNodes(UIGadgetFFTOMenuButtonLeft *g, void *owner, GUINode *root, int row_key)`
- **Callers:** sub_140121B4C, FacilityTop_BindNodes
- **Callees:** UIName_Key, GUINode_FindDescendant, Str_Format, UIRadioButtonMenu_AddItem, MenuButtonLeft_SetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds the left menu button gadget to its GUI nodes and fills it from a UIMenuButtonLeft row.

## Behavior

- V: the node 'Button01' under the root becomes the column node (+320); 'Button01'..'Button03' are then looked up beneath it.
- V: per button found: slot i's node; the owner's id (owner +8) goes into the node's four-entry owner list at +584 (first free entry, or kept when present); node +544 = 11 and +548 = i; node byte +557 = 0; the 'IconCheck' node goes to slot +8; the node joins the radio button menu (+24).
- I: +544 / +548 are the tag GUI events carry back (the confirm window's option nodes carry 5 there).
- V: a row key above 0 calls MenuButtonLeft_SetRow.

## State touched

- Calls: [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [Str_Format](Str_Format.md), [UIRadioButtonMenu_AddItem](UIRadioButtonMenu_AddItem.md), [MenuButtonLeft_SetRow](MenuButtonLeft_SetRow.md)
- Writes: [UIGadgetFFTOMenuButtonLeft](../structs/UIGadgetFFTOMenuButtonLeft.md), [MenuButtonSlot](../structs/MenuButtonSlot.md)

## Referenced by

- Called by: [FacilityTop_BindNodes](FacilityTop_BindNodes.md)

## Open questions

None recorded.
