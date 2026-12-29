# TextSlot_Apply

- **Address:** `0x14028F754`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TextSlot_Apply(TextSlot *slot, bool clear_when_empty)`
- **Callers:** 106 functions (dialogs, help panels, confirm windows, the inventory screen ...)
- **Callees:** GUITextNode_SetTextById, GUITextNode_SetTextExpanded, GUITextNode_SetString

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a text slot on its text node: by text id, else by its own string, else (when asked) an empty string.

## Behavior

- V: the slot holds the text node at +16, a string at +32 (its length at +48, its capacity at +56: above 15 the characters are behind a pointer) and a text id at +96; +64 is passed to every setter.
- V: with no node it does nothing. A non-zero text id is drawn with GUITextNode_SetTextById; else a non-empty string with GUITextNode_SetTextExpanded; else, when the second argument is set, the empty string with GUITextNode_SetString.

## State touched

- Calls: [GUITextNode_SetTextById](GUITextNode_SetTextById.md), [GUITextNode_SetTextExpanded](GUITextNode_SetTextExpanded.md), [GUITextNode_SetString](GUITextNode_SetString.md)

## Referenced by

- Called by: [BUi_CommandAddonBind](BUi_CommandAddonBind.md), [BUi_CommandAddonSetListTitle](BUi_CommandAddonSetListTitle.md), [BattleDialog_SetArgs](BattleDialog_SetArgs.md), [BattleDialog_SetMessage](BattleDialog_SetMessage.md), [BattleDialog_SetTextWithArgs](BattleDialog_SetTextWithArgs.md), [InventoryScreen_ApplyTab](InventoryScreen_ApplyTab.md), [TopBar_ShowGil](TopBar_ShowGil.md), [UnitInfoPanel_Fill](UnitInfoPanel_Fill.md)

## Notes

Name is ours (was sub_14028F754).

## Open questions

None recorded.
