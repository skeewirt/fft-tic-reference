# UIFFTOFacilityTopBase

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The base of the town facility top menus (tavern and the other facility tops): help text, left menu buttons, tabs and the background picture.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="vtable"></a>`0x0` | vtable | `pointer` | V | Vtable 0x140716890. |
| <a id="help_text_area"></a>`0x8` | help_text_area | `UIGadgetFFTOTextArea` | V | Text area of the help line (104 bytes; text id at its +96 = top +104). |
| <a id="unknown_112"></a>`0x70` | unknown_112 | `pointer` | ? | Cleared by the constructor; not read here. |
| <a id="buttons"></a>`0x78` | buttons | `UIGadgetFFTOMenuButtonLeft` | V | The left menu buttons; button i's help text is at +464 + 24 x i. |
| <a id="tabs"></a>`0x218` | tabs | `bytes[72]` | V | The tab gadget, embedded (constructed in place by sub_1402AC00C, bound by MainTab_BindNodes on top +536). |
| <a id="root_node"></a>`0x260` | root_node | `pointer` | V | The root node given to FacilityTop_BindNodes. |
| <a id="root_info"></a>`0x268` | root_info | `pointer` | V | sub_1400F70F8(root). |
| <a id="background_part"></a>`0x270` | background_part | `pointer` | V | The 'ImageBG' image part whose picture FacilityTop_BindNodes set. |
| <a id="unknown_632"></a>`0x278` | unknown_632 | `uint8` | ? | Cleared by the constructor; not read here. |

## Behavior

- V: the background picture is UITexturePath row (texture_row + period index), the period index coming from user situations 1010 / 1020.

## Referenced by

- Read by: [FacilityTop_ShowHelpText](../functions/FacilityTop_ShowHelpText.md)
- Written by: [FacilityTop_BindNodes](../functions/FacilityTop_BindNodes.md), [FacilityTop_Ctor](../functions/FacilityTop_Ctor.md)

## Notes

Names are ours.

## Open questions

None recorded.
