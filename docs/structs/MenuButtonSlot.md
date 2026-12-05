# MenuButtonSlot

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One button slot of the left menu button gadget (UIGadgetFFTOMenuButtonLeft): three slots from gadget +328.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="button_node"></a>`0x0` | button_node | `pointer` | V | The 'Button0n' node. |
| <a id="icon_check_node"></a>`0x8` | icon_check_node | `pointer` | V | The 'IconCheck' node. |
| <a id="help_text"></a>`0x10` | help_text | `int32` | V | The button's help text id, from the row's help_texts list (+0x10). |

## Referenced by

- Read by: [FacilityTop_ShowHelpText](../functions/FacilityTop_ShowHelpText.md), [MenuButtonLeft_SetButtonEnabled](../functions/MenuButtonLeft_SetButtonEnabled.md)
- Written by: [MenuButtonLeft_BindNodes](../functions/MenuButtonLeft_BindNodes.md), [MenuButtonLeft_SetRow](../functions/MenuButtonLeft_SetRow.md)

## Notes

Names are ours. The gadget holds the key at +400, the button count at +408 and the column node at +320.

## Open questions

None recorded.
