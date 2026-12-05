# SubTabSlot

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One tab slot of the tab-row gadget: up to seven slots from gadget +16 (the count is at +928, the selected tab at +924).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="tab_node"></a>`0x0` | tab_node | `pointer` | V | The TabButton node. |
| <a id="title_text"></a>`0x8` | title_text | `int32` | V | Title text id = the UISubTab row's ui_text (+0x4); shown in 'Text00' when the tab is selected. |
| <a id="help_text"></a>`0xC` | help_text | `int32` | V | The row's +0x8 (help_text): the text id of the tab's help line. The Inventory screen (gadget at screen +0xAE0) reads the selected tab's value in InventoryScreen_ApplyTab and draws it under the list through TextSlot_Apply ('View all the shields in your possession.'; seen live 2026-12-05). |
| <a id="collision_part"></a>`0x10` | collision_part | `int32` | V | The Collision00 part of the button. |

## Behavior

- V: the slots start at gadget +16 and are 24 bytes apart (TabRow_SetSubTabs).

## Referenced by

- Written by: [TabRow_BindNodes](../functions/TabRow_BindNodes.md), [TabRow_SetSubTabs](../functions/TabRow_SetSubTabs.md)

## Notes

Names are ours.

## Open questions

None recorded.
