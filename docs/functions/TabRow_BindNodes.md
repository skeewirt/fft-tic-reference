# TabRow_BindNodes

- **Address:** `0x1402A84D4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TabRow_BindNodes(TabRowGadget *g, GUINode *root, GUINode *text_owner)`
- **Callers:** sub_1402A2FE8
- **Callees:** UIName_Key, GUINode_FindPartByName, GUINode_FindDescendant, Str_Format, UIRadioButtonMenu_AddItem, sub_1402A83A0, TabRow_SetSubTabs

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds the tab-row gadget to its GUI nodes and fills it with sub-tab set 0.

## Behavior

- V: resets the gadget (+640 = 0, forced index +904 = -1, +908 = -1, bytes +912..+914 = 0) and keeps the root at +240.
- V: the 'Text00' text part (kind 3) of the second node argument goes to +248 (null when absent).
- V: for 'TabButton01'..'TabButton07' under the root: slot i (24 bytes from +16) gets the node and its 'Collision00' part (+16 of the slot); the node pointer is also kept at +184 + 8 x i when its component kind (+536) is 6; each is added to the radio button menu at +624.
- V: the 'PushLeft' and 'PushRight' nodes are bound (sub_1402A83A0) to the button parts at +256 and +440 with input actions 39 and 40.
- V: ends with TabRow_SetSubTabs(g, 0, 1).

## State touched

- Calls: [UIName_Key](UIName_Key.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [Str_Format](Str_Format.md), [UIRadioButtonMenu_AddItem](UIRadioButtonMenu_AddItem.md), [TabRow_SetSubTabs](TabRow_SetSubTabs.md)
- Writes: [TabRowGadget](../structs/TabRowGadget.md), [SubTabSlot](../structs/SubTabSlot.md)

## Open questions

None recorded.
