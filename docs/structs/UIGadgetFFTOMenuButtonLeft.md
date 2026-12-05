# UIGadgetFFTOMenuButtonLeft

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 416 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The left menu button gadget: a column of up to three buttons filled from a UIMenuButtonLeft row. Built by MenuButtonLeft_Ctor; used by the facility top menus (at +120) and the status screen (at +0x18E8).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="vtable"></a>`0x0` | vtable | `pointer` | V | Vtable 0x1407169C8. |
| <a id="menu_interface_vtable"></a>`0x10` | menu_interface_vtable | `pointer` | V | Vtable 0x140716978 of the menu interface: slot 1 MenuButtonLeft_PlayBackSound, slot 3 MenuButtonLeft_StepCursor. Those functions receive this address, so their offsets are 16 lower than the gadget's. |
| <a id="radio_menu"></a>`0x18` | radio_menu | `UIGadgetFFTORadioButtonMenu` | V | The radio button menu the buttons join (UIRadioButtonMenu_AddItem). |
| <a id="radio_index"></a>`0x130` | radio_index | `int32` | V | The radio menu's current index, read after UIMenuFunction_OnInput; 0 or more replaces the cursor. |
| <a id="auto_confirm"></a>`0x138` | auto_confirm | `uint8` | V | Answers the cursor without a confirm press (MenuButtonLeft_OnInput). |
| <a id="column_node"></a>`0x140` | column_node | `pointer` | V | The node 'Button01' under the root; the buttons are looked up beneath it; its +496 is the focus owner. |
| <a id="slots"></a>`0x148` | slots | `MenuButtonSlot[3]` | V | The three 24-byte button slots (node, IconCheck node, help text id). |
| <a id="row_key"></a>`0x190` | row_key | `int32` | V | The UIMenuButtonLeft row shown; -1 after construction. |
| <a id="cursor"></a>`0x194` | cursor | `int32` | V | The button under the cursor; the confirm answer. |
| <a id="button_count"></a>`0x198` | button_count | `int32` | V | Number of buttons (1 after construction, at most 3). |

## Behavior

- V: back answers 100; confirm answers the cursor; a cursor change plays SeDefine key 17, the back sound is key 15.

## Referenced by

- Read by: [MenuButtonLeft_OnInput](../functions/MenuButtonLeft_OnInput.md), [MenuButtonLeft_SetFocus](../functions/MenuButtonLeft_SetFocus.md)
- Written by: [MenuButtonLeft_BindNodes](../functions/MenuButtonLeft_BindNodes.md), [MenuButtonLeft_Ctor](../functions/MenuButtonLeft_Ctor.md), [MenuButtonLeft_OnInput](../functions/MenuButtonLeft_OnInput.md), [MenuButtonLeft_StepCursor](../functions/MenuButtonLeft_StepCursor.md)

## Notes

Names are ours. The size is the distance to the next member of the facility top (+120 to +536) (I).

## Open questions

None recorded.
